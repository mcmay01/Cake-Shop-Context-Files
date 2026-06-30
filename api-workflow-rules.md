# API Workflow Rules – Cake Shop Management System

## 1. Overview
This document defines the **API contract** for internal (Inertia/AJAX) and external (webhook) communication. The system uses a hybrid approach:
- **Inertia Server-Side Routing** – For page navigation and initial props (no explicit REST endpoints for SPA views).
- **Webhook Endpoints** (REST) – For external payment gateways (Flutterwave/Pesapal).
- **AJAX Endpoints** (REST) – For admin bulk actions, live search, and reports export (optional, where Inertia is overkill).

All internal admin AJAX endpoints are prefixed with `/api/admin/` and secured with **Sanctum** token or session-based authentication.

---

## 2. Authentication & Authorization

| Context | Method | Middleware |
|---------|--------|------------|
| **Inertia Web Routes** (`web.php`) | Session-based (Laravel's `auth` guard) | `auth`, `verified`, `can:permission` |
| **Internal Admin AJAX** (`api.php`) | Sanctum token (Bearer) or session | `auth:sanctum`, `can:permission` |
| **External Webhooks** (`api.php`) | No auth; uses signature verification (HMAC) | Custom middleware `VerifyWebhookSignature` |

### Rule #1 – Session vs Token
- Use **session** for all Inertia-driven endpoints (they share the same domain).
- Use **Sanctum tokens** for any AJAX call that originates from a mobile app or third-party integration in the future.
- **Never** mix guards. Always specify `auth:sanctum` explicitly for token-protected routes.

### Rule #2 – Permission Granularity
Every admin endpoint must check permissions via Laravel's `can` middleware or `Gate::authorize()` inside controllers.  
Use the same permission strings from `PermissionEnum::<PERMISSION>->value` to keep them type‑safe.

### Rule #2.1 – Route Role Middleware
All admin routes must be grouped under `->middleware(['auth', 'role:admin|cashier|inventory_manager'])` using Spatie's `RoleMiddleware`. The `role` middleware parameter must match exactly the string values from `RoleEnum` (e.g., `admin`, `cashier`, `inventory_manager`). For routes that require a single specific role, use `role:admin`; for multiple, use `role:admin|cashier`. This replaces manual `can:` checks for basic access – use `can:` only for fine‑grained permissions (e.g., `can:edit_products`).

---

## 3. Webhook Handling (Flutterwave / Pesapal)

### Endpoint URIs
```
POST /api/webhooks/flutterwave
POST /api/webhooks/pesapal
```

### Processing Flow (Mandatory)
1. **Signature Verification** – Verify HMAC-SHA256 signature using gateway-provided secret.
2. **Idempotency Check** – Store `transaction_id` in `payments.transaction_id` (unique index). If transaction already exists with `status = success`, ignore duplicate webhook (return 200 OK).
3. **Payload Validation** – Validate mandatory fields (`transaction_id`, `status`, `amount`, `currency`). Reject malformed payloads with `422`.
4. **Atomic Update** – Wrap order/payment updates in a database transaction.
5. **Dispatch Jobs** – On success: dispatch `DeductInventoryJob` (deduct from `product_variants.stock_quantity`), `SendOrderConfirmationEmailJob` (with PDF receipt), and `GenerateReceiptJob` (if not generated inline).
6. **Logging** – Log every incoming webhook (raw payload + parsed) to `logs/webhooks.log` or `activity_log` table.
7. **Response** – Always return `HTTP 200 OK` with `{"status":"received"}` to avoid gateway retries. Return `4xx` only for permanent failures (malformed payload).

### Rule #3 – Webhook Failover
If the webhook fails (e.g., signature mismatch), the admin can manually mark the payment as "success" via the admin panel. This triggers the same inventory deduction job manually.

### Rule #4 – Development Mode
In local/staging, use a webhook testing tool (e.g., ngrok). Set `APP_WEBHOOK_DEBUG=true` to bypass signature verification (never enable in production).

---

## 4. Internal AJAX Endpoints (Bulk Actions & Utilities)

These are JSON-response endpoints used for UX improvements (e.g., bulk restore, bulk delete, live stock updates). They are defined in `routes/api.php` under the `/api/admin` prefix.

| Method | Endpoint | Purpose | Permissions |
|--------|----------|---------|-------------|
| `PATCH` | `/api/admin/trash/bulk-restore` | Restore multiple items | `restore_items` |
| `DELETE` | `/api/admin/trash/bulk-force-delete` | Permanently delete multiple items | `permanently_delete_items` |
| `POST` | `/api/admin/inventory/adjust-bulk` | Bulk stock adjustments (per variant) | `adjust_inventory` |
| `GET` | `/api/admin/reports/export/{slug}` | Download CSV/PDF of a report | `view_reports` |
| `POST` | `/api/admin/orders/{order}/status` | Update order status via dropdown | `edit_orders` |
| `POST` | `/api/cart/sync` | Merge session cart into database cart after login | authenticated |
| `POST` | `/api/admin/quotes/{quote}/convert` | Convert a custom quote to an order | `manage_quotes` |

### Rule #5 – Request/Response Format for AJAX
**Request**: Always send `Content-Type: application/json`.  
**Success Response**:
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": { ... }
}
```
**Error Response**:
```json
{
  "success": false,
  "message": "Validation error",
  "errors": { "field": ["Error message"] }
}
```
Use HTTP status codes semantically: 200, 201, 422, 403, 404, 500.

### Rule #6 – Bulk Action Payload Structure
All bulk endpoints accept an array of items where each item has an entity and id (or just id if entity is inferred from the URL).
```json
{
  "items": [
    { "entity": "products", "id": 10 },
    { "entity": "variants", "id": 45 }
  ]
}
```
The backend returns the count of affected rows.

---

## 5. Spatie Query Builder – Filtering & Sorting Rules

All index tables (Products, Orders, Inventory, Customers, Quotes) must use `spatie/laravel-query-builder` for filtering, sorting, and includes (eager loading).

### Rule #7 – Naming Conventions
- **Filters**: Use camelCase in the URL query string, e.g., `?filter[stockLt]=5` (for "stock less than 5").
- **Sorts**: Use `?sort=-created_at` (negative for descending).
- **Includes**: Use `?include=variants,media`.

### Rule #8 – Allowed Filters (per entity)

| Entity | Allowed Filters | Allowed Sorts |
|--------|-----------------|---------------|
| Products (with variants) | category, price_min, price_max, has_variants, is_published, created_at | name, base_price_usd, created_at |
| Variants (standalone) | product_id, sku, stock_lt, price_min | sku, stock_quantity, price_usd |
| Orders | status, date_from, date_to, cashier_id, payment_gateway | order_number, total_usd, created_at |
| Inventory Movements | variant_id, movement_type, date_from, date_to | created_at |
| Customers | opt_in_marketing, tags, created_at | total_spent_usd, orders_count, created_at |
| Custom Quotes | status, date_from, date_to | created_at, quoted_price_usd |

### Rule #9 – Default Pagination
All index endpoints default to `paginate(25)`. Frontend uses shadcn `<Pagination>` component. Allow `?per_page=50|100` but cap at 100 to prevent performance issues.

---

## 6. Inertia – Server-Side Data Passing (Props)

Inertia serves as the primary "API" for page rendering. All data passed from controller to view must be:
- **Normalized**: Use Laravel Resource classes (e.g., `ProductResource`, `OrderResource`) for consistency and to avoid exposing raw model attributes.
- **Cached where appropriate**: Dashboard KPI data should be cached in Redis (e.g., `cache()->remember('dashboard_kpi', 600, fn() => ...)`).
- **Typed**: Use TypeScript on the frontend. Generate type definitions via `inertia:types` or manual `.d.ts` for props.

### Rule #10 – Inertia Shared Data
Use `App\Http\Middleware\HandleInertiaRequests::share()` to provide global data:
- `auth.user` – Current user with roles/permissions.
- `trashCount` – Total soft-deleted items (for badge).
- `currencyRates` – Current USD/UGX exchange rate.
- `notifications` – Unread system notifications.

---

## 7. Rate Limiting & Throttling

- Apply `throttle:60,1` (60 requests per minute) to all `/api/admin/*` endpoints to prevent brute force.
- Apply stricter `throttle:5,1` to login and checkout endpoints.
- Apply `throttle:10,1` to `/api/cart/sync` to prevent abuse.

### Rule #11 – Webhook Exemption
Webhooks are exempt from rate limiting. Instead, implement a custom `ThrottleWebhooks` middleware that allows bursts but blocks repeated failures from the same IP after 10 failures per hour.

---

## 8. CORS Configuration

`config/cors.php` – Allow only:
- **Allowed origins**: `null` (for mobile) + your production domain. For webhooks, allow `*` only if you verify signatures (recommended to restrict to known IP ranges).
- **Allowed methods**: GET, POST, PUT, PATCH, DELETE.
- **Allowed headers**: Content-Type, Authorization, X-Requested-With.

### Rule #12 – Webhook CORS
Webhook endpoints should have CORS disabled or minimal, as they are called server-to-server. Use `withoutMiddleware` in the route group for webhooks.

---

## 9. Versioning Strategy
The internal API is not versioned (v1 implied) because it changes with the app. However, if you ever expose a public API for third-party integrations, prefix routes with `/api/v1/`. For now, all internal endpoints use `/api/admin/` and webhooks use `/api/webhooks/`.

---

## 10. Error & Exception Handling (JSON Responses)

Override `App\Exceptions\Handler` to return JSON for all API requests (check `$request->expectsJson()`).

**Standard Error Structure**:
```json
{
  "success": false,
  "message": "Human-readable error message",
  "code": "ERROR_CODE_STRING",
  "data": null
}
```
**HTTP Status Mapping**:
- 403 – Permission denied.
- 422 – Validation failure (include errors object).
- 404 – Resource not found.
- 500 – Server error (do not expose trace in production).

### Rule #13 – Logging
Log all 500 errors to `logs/laravel.log` and send critical errors to a monitoring service (e.g., Sentry/Bugsnag) via `App\Exceptions\Handler` in production.

---

## 11. Database Performance for API Queries
- Index every foreign key and every column used in WHERE or ORDER BY clauses for filtered tables.
- Use `with()` (eager loading) to prevent N+1 queries in list endpoints.
- Use `select()` to only fetch needed columns for large datasets.
- Use cursor pagination for very large datasets (optional, but recommended if orders exceed 10k rows).

---

## 12. Entity-Specific API Rules

### Custom Quotes
- `POST /custom-quote` – public, no auth. Requires email, phone, size, flavor, design_description. Stores status = `pending`.
- `GET /admin/quotes` – requires `manage_quotes` permission.
- `PATCH /admin/quotes/{quote}` – requires `manage_quotes`. Admin can set `quoted_price_usd/ugx`, `status = 'quoted'`, and add `admin_notes`.
- `POST /admin/quotes/{quote}/convert` – requires `manage_quotes`. Converts to order, sets status = 'converted', links `converted_order_id`.

### Contact Submissions
- `POST /contact` – public, no auth. Requires name, email, subject, message. Stores status = `pending`.
- `GET /admin/contact` – requires `view_contacts` permission.
- `PATCH /admin/contact/{id}/status` – requires `edit_contacts` permission. Accepts status field.

### Terms of Service
- `GET /terms` – public, no auth. Returns active version.
- `GET /admin/terms` – requires `manage_terms` permission.
- `POST /admin/terms` – requires `manage_terms`. Creates new version. If `is_active` is true, deactivates all others.
- `PUT /admin/terms/{id}` – requires `manage_terms`. Only allowed if `is_active = false` (draft).

### Cart Sync
- `POST /api/cart/sync` – authenticated. Accepts array of `{variant_id, quantity, attributes}`. Merges with existing DB cart, returns updated cart totals. Rate-limited to 10 requests per minute.

---

## 13. API Documentation
For internal reference, maintain a Postman Collection or OpenAPI spec. Key endpoints to document:
- All admin bulk actions.
- Webhook payload schemas (sample requests).
- Report export endpoints.
- Cart sync endpoint.
- Custom quote conversion endpoint.

Place the documentation in `/docs/api/` within the repository.

---

## 14. Environment Variables for API

Add these to `.env`:
```
# Webhook Signatures
FLUTTERWAVE_SECRET_HASH=
PESAPAL_CONSUMER_KEY=
PESAPAL_CONSUMER_SECRET=

# Rate Limiting
API_THROTTLE=60,1
WEBHOOK_THROTTLE=10,60

# CORS
CORS_ALLOWED_ORIGINS=

# Exchange Rate (free API)
EXCHANGE_RATE_API_KEY=
```

---

## Summary – Do's and Don'ts

| Do | Don't |
|----|-------|
| Use Inertia for page rendering and full-page CRUD. | Expose raw model data via Inertia – always use Resources. |
| Verify every webhook signature. | Accept unsigned webhooks in production. |
| Use `onlyTrashed()` for trash endpoints. | Hard-delete without logging to activity log. |
| Cache heavy dashboard/report queries. | Run uncached aggregation queries on every page load. |
| Return 200 OK to webhooks even for duplicates. | Return 4xx/5xx that cause gateway retries for idempotent events. |
| Document all AJAX endpoints in code comments. | Write API endpoints without permission checks. |
| Place admin‑layout components in `components/admin/` and primitives in `components/core/`. | Mix layout components with generic components in the same folder. |
| Use `role:admin|cashier` middleware for route groups. | Hardcode role strings – use Enums instead. |
