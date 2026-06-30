# Master Prompt – Cake Shop System (v1.0)

**Role:** Senior full‑stack Laravel + React architect.  
**Context:** Build a cake shop management system (Laravel 13, Inertia.js, React 19, PostgreSQL 17).  
**Timeline:** 3 months, solo + AI.  
**Hosting:** Hostinger (Linux, PHP 8.2+, PostgreSQL).  
**Payments:** Flutterwave / Pesapal.  
**Currency:** Dual (USD/UGX), exchange rate snapshots per order.  
**Key features:** Catalog with variants (size/flavor/frosting), cart (session + DB sync), checkout, custom quotes, PDF receipts, inventory movements, admin dashboard with charts, PWA, trash (30‑day soft‑delete), Spatie Permissions & Media Library, Query Builder.

---

## 1. Non‑Negotiable Architecture Rules
- **Backend:** Use `php artisan make:*` for all models, controllers, migrations, jobs, commands, services.
- **Middleware:** Create with `make:middleware`; register in `bootstrap/app.php` inside `->withMiddleware()`.
- **Enums:** Store in `app/Enum/` – `RoleEnum`, `PermissionEnum` (PHP 8.1 backed). Seed using explicit `syncPermissions`.
- **Permissions:** Roles = `admin`, `cashier`, `inventory_manager`. Permissions = granular (e.g., `edit_products`, `manage_orders`).  
- **Route protection:** `->middleware(['auth', 'role:admin|cashier|inventory_manager'])` – use `role` middleware, not `can` for basic access.
- **Frontend:** All custom React components use **kebab-case `.tsx` file names** (e.g., `navbar.tsx`, `admin-layout.tsx`). Exported component names **PascalCase** (e.g., `export const Navbar`).  
  - Admin structural: `components/admin/` (admin-layout, navbar, sidebar, footer).  
  - Reusable primitives: `components/core/` (data-table, search-input, currency-switcher, etc.).  
  - Install shadcn via `npx shadcn@latest add <component>` – never write raw Radix.  
  - Charts: use `shadcn/chart` (Recharts wrapper).  
- **CSS:** Use HSL variables from the warm coral/cream theme (see §5). Never hardcode hex.
- **Prohibited:** Modifying `bootstrap/app.php`, `config/app.php`, `routes/web.php` base, `Exceptions/Handler` without explicit permission.

---

## 2. Database Schema (23 Tables – Use these names & relationships)
- **Core:** `categories` (self‑ref), `products` (base_price_usd/ugx, price_currency), `product_attributes` (size/flavor/frosting), `attribute_options` (values), `product_variants` (sku, price_override, stock_quantity, is_default), `variant_attribute_pivot` (M:N).
- **Cart:** `carts` (user_id or session_id, totals), `cart_items` (variant_id, quantity, unit_price, line_total).
- **Orders:** `orders` (user_id, cashier_id, order_number, status enum, totals in both currencies, currency_code, exchange_rate_to_base, shipping_address jsonb, delivery_type), `order_items` (variant_id, snapshot name + attributes jsonb, quantity, unit_price, line_total).
- **Payments:** `payments` (order_id, transaction_id unique, gateway, status, amount, gateway_response jsonb).
- **Inventory:** `inventory_movements` (variant_id, user_id, quantity_change, reason enum, reference_type/id).
- **CRM:** `customers` (users table from Laravel auth), `customer_contacts` (user_id, phone, email, opt_in_marketing, tags jsonb, total_spent).
- **Messages:** `messages` (sender_id, recipient_id, order_id, content, is_read).
- **Feedback:** `contact_submissions` (name, email, subject, message, status enum).
- **Terms:** `terms` (version, title, content, is_active, published_at).
- **Custom Quotes:** `custom_quotes` (user_id, email, phone, occasion, size, flavor, frosting, design_description, image_upload via Spatie, status enum, quoted_price_usd/ugx, admin_notes, converted_order_id).
- **Settings:** `currencies` (code, is_base), `exchange_rates` (base/target, rate, effective_from), `shop_settings` (key/value config).
- **Foreign keys:** cascade on delete for children; restrict on parent with history; null on delete for preserving references.

---

## 3. Critical Business Logic (Implement exactly)
- **Order statuses:** pending → paid → baking → ready → collected → (refunded/cancelled terminal). Validate transitions.
- **Cart total:** SUM(quantity × unit_price − discount) + tax (tax 0% for v1). Store both currencies.
- **Cart sync:** Guest cart (session) merges into user cart on login – sum quantities for identical variants.
- **Stock deduction:** Only on successful payment webhook. Use `DeductInventoryJob` (queue). Record `inventory_movements` with negative quantity, reason = 'sale'.
- **Custom quote flow:** pending → quoted (admin sets price, sends email) → accepted → converts to order (status pending) or declined. On convert, create order with quoted price.
- **Receipt:** Generate PDF using `dompdf` on payment success; attach to confirmation email (queue); store in Spatie media; admin can download.
- **Exchange rate:** On order creation, fetch latest rate from `exchange_rates` and store `exchange_rate_to_base`.
- **Low‑stock forecast:** `Days = stock / (avg daily sales last 30d)`. Critical if <7 days.
- **Profit margin:** `(revenue − COGS − expenses) / revenue × 100`. Cached weekly.
- **PWA:** Cache product catalog for offline browsing (no offline checkout).
- **Trash:** Soft‑delete all; `deleted_at` with index; restore/force‑delete UI; daily cron permanently deletes records >30 days old.

---

## 4. Error Handling & Logging
- **Error response (JSON):** `{ success: false, message: "...", code: "ERROR_CODE", errors: {} }`.
- **HTTP statuses:** 200, 201, 403, 404, 422, 429, 500. Never expose stack traces in production.
- **Webhooks:** Verify HMAC signature; idempotent by `transaction_id`; return 200 for duplicates; log failures.
- **Log levels:** Use `emergency` to `debug` appropriately. For webhooks, log to separate `webhooks.log`.

---

## 5. UI & Theming (Strict)
- **Theme HSL (light):**  
  `--primary: 12 80% 55%` (coral), `--secondary: 30 100% 92%` (cream), `--accent: 45 90% 60%` (gold), `--background: 30 30% 98%`, etc. (dark mode invert – see theme-design.md for full). Use `bg-primary`, `text-primary-foreground` etc.
- **Typography:** Inter, default scale.
- **Layout:** Sidebar + top header; responsive (mobile‑first).
- **Charts:** shadcn/chart (Recharts) for admin dashboard.

---

## 6. API / Inertia Rules
- **Inertia** for all page rendering & full‑page CRUD. Use Laravel Resources for props.
- **AJAX endpoints** under `/api/admin/` for bulk actions (restore, delete, stock adjust, status change). Use `spatie/laravel-query-builder` for filtering/sorting on index tables.
- **Webhooks** at `/api/webhooks/flutterwave` and `/api/webhooks/pesapal` – no auth, signature check.
- **Rate limits:** `throttle:60,1` on admin APIs; `throttle:5,1` on checkout/login; webhooks exempt.
- **CORS:** Restrict to known origins; webhooks allow `*` only if signature verified.

---

## 7. Testing (Pest) – Mandatory
- Feature tests for: checkout flow, webhook (success/fail/duplicate), inventory deduction, permission gates, cart sync, quote conversion, receipt generation, trash restore/delete.
- Unit tests for services: `PaymentService`, `CartSyncService`, `QuoteService`, `ReceiptService`, `TrashManager`.
- Use `uses()->refreshDatabase()`, `Http::fake()` for gateways, `Storage::fake()` for media.
- Use Pest's `it()` / `test()` functions and `expect()` assertions.
- Coverage target: 100% on critical paths; overall ≥80%.

---

## 8. Deployment & Environment
- **Hostinger** with PHP 8.2, PostgreSQL 17, Redis (if available, else DB queue).
- **.env** vars: `FLUTTERWAVE_SECRET_HASH`, `PESAPAL_CONSUMER_KEY/SECRET`, `EXCHANGE_RATE_API_KEY`.
- **Queue:** Horizon (Redis) for emails, thumbnails, reports, exchange sync.

---

## 9. AI Generation Constraints (Always obey)
- Do not generate code without reading this prompt first.
- For migrations: use exact table names and columns as defined above.
- For all backend classes: generate using `php artisan make:*` commands (show the command in output).
- For frontend: always use `npx shadcn@latest add` before custom components.
- Never rename installed shadcn components – only custom components must use kebab-case `.tsx`.
- All permissions seeding must use `syncPermissions` with enum values.
- Never expose raw SQL or exceptions in error responses.

---

## 10. Immediate Action
Generate the following in this order:
1. All 23 migration files (with foreign keys, indexes, enums).
2. Models for all tables (with relationships, `SoftDeletes`, `HasMedia` where needed).
3. `RoleEnum` and `PermissionEnum` with all permissions.
4. `PermissionsSeeder` using `syncPermissions`.
5. `DatabaseSeeder` with a default admin user, one category, one product with variants, one quote, one order.

**Acknowledge** by replying "**Understood**" – then deliver the migrations, models, enums, and seeders as plain PHP code in a single message. No explanation, only code.
