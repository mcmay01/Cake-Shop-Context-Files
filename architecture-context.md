# Architecture Context – Cake Shop Management System

## 1. System Overview
A monolithic web application built with **Laravel 13**, **Inertia.js**, and **React 19**, serving as a unified operational hub for a cake shop. It replaces fragmented manual processes with integrated ordering, inventory, staff management, finance tracking, customer CRM, and payments.

## 1.1 Database Schema Blueprint
The **complete, authoritative blueprint** for the database is documented in **`context/database-schema.md`**. This file contains:
- A Mermaid ER diagram visualising all 23 tables and relationships.
- The exact migration execution order.
- Detailed field‑by‑field definitions for every table, including data types, nullability, defaults, indexes, and foreign key constraints.

Any AI generating models, migrations, or queries **must** reference `database-schema.md` as the single source of truth for the data model.

## 2. High-Level Architecture Layers

| Layer | Technology | Responsibility |
|-------|------------|----------------|
| **Presentation** | React 19 + Inertia + Tailwind + shadcn/ui | Renders server-side driven SPA pages (Admin Dashboard + Customer Storefront) with PWA capabilities. Uses `shadcn/chart` for all visualizations. |
| **Application** | Laravel 13 Controllers / Services / Form Requests | Orchestrates business logic, validates requests, handles authentication/authorization. |
| **Domain** | Eloquent Models + Spatie Packages + Enums | Encapsulates business rules (inventory, ordering, payments). Uses Spatie Permissions, MediaLibrary, QueryBuilder. **All roles/permissions are defined as PHP Enums in `app/Enum/`** (e.g., `RoleEnum`, `PermissionEnum`). |
| **Infrastructure** | PostgreSQL 17, Redis, File Storage | Persistent storage, caching/queues, media processing (Spatie MediaLibrary with conversions). |

## 3. Data Flow Patterns

### Standard CRUD Flow
`Browser (Inertia) → Route → Middleware (Auth + Role) → Controller → Service → Model → Database → Inertia Response`

### Cart Handling (Session ↔ Database Sync)
- **Guest users**: Cart data is stored in the session (product variant ID, quantity, selected attributes).
- **Logged‑in users**: Cart data is persisted in the `carts` database table (linked to `user_id` and `product_variant_id`).
- **Sync on login**: When a guest logs in, the session cart is merged into the database cart (quantities are summed for identical variants), and the session cart is cleared.

### Payment Checkout Flow (Flutterwave / Pesapal)
1. Customer submits order → `OrderController` creates `order` (status: pending).
2. Redirect to Flutterwave/Pesapal hosted page.
3. Gateway sends webhook to `/api/webhooks/{gateway}`.
4. Webhook controller verifies signature → updates `payments` & `orders` status.
5. Dispatches `DeductInventoryJob` and `SendOrderConfirmationEmailJob` to Horizon queue.
6. Admin can manually verify/refund via admin panel if webhook fails.

### Custom Quote Flow
1. Customer fills custom cake form (size, flavor, design, upload image).
2. Submission stored in `custom_quotes` table with status `pending`.
3. Admin reviews, sets price, changes status to `quoted`.
4. Customer receives email with quote; can accept → converts to order.

### Receipt Generation Flow
- On payment success, `ReceiptService` generates PDF using `dompdf`/`barryvdh/laravel-dompdf`.
- Receipt includes order details, customer info, payment reference, and a unique QR code.
- Attached to confirmation email and available for download in admin/customer dashboard.

### Soft-Delete & Trash Flow
1. User deletes item → `SoftDeletes` trait sets `deleted_at`.
2. Item appears in `/admin/trash/{entity}`.
3. User restores → `deleted_at = null`.
4. User forces permanent delete → `forceDelete()` (also clears media files).
5. Automated daily cron (`PermanentDeleteSoftDeleted`) permanently removes records with `deleted_at < now() - 30 days`.

## 4. Service & Repository Strategy
- **Thin Controllers**: Handle HTTP logic, validation via Form Requests, call Services.
- **Services** (e.g., `PaymentService`, `TrashManager`, `ReportGenerator`, `CartSyncService`, `VariantGenerator`, `ReceiptService`, `QuoteService`): House complex business logic.
- **No formal Repository layer initially** (use Eloquent directly in Services), but keep logic abstracted to facilitate future refactoring.

## 5. Queue Architecture (Laravel Horizon)
- **Redis driver** for low-latency.
- **Jobs**:
  - `GenerateProductThumbnails` (images).
  - `DeductInventoryJob` (after successful payment).
  - `SendOrderConfirmationEmail` / `SendLowStockAlert`.
  - `GenerateWeeklyReports` (cache reports every Sunday).
  - `SyncExchangeRates` (daily USD/UGX).
  - `PermanentDeleteSoftDeleted` (daily at 02:00 AM).
  - `SendQuoteEmail` (when admin creates a quote).

## 6. Security & Middleware Stack
- **Sanctum**: API token auth for webhooks (future mobile).
- **Spatie Permissions**: Granular middleware (`can:edit_products`) for every admin route.
- **Role-based route protection**: Routes explicitly use Spatie's `role` middleware – e.g., `->middleware(['auth', 'role:admin|cashier|inventory_manager'])`. The `role` middleware is registered in `bootstrap/app.php` using `->withMiddleware()` (Laravel 13 no longer has a `Kernel.php` file).
- **Custom middleware creation**: AI must create new middleware using `php artisan make:middleware` and then register it manually in `bootstrap/app.php` within the `->withMiddleware()` closure – **never** modify `bootstrap/app.php` without explicit user permission.
- **Enum-based permissions**: `PermissionEnum::EDIT_PRODUCTS->value` used in gate/policies, ensuring type safety.
- **Rate Limiting**: Applied to checkout and login endpoints.
- **CSRF Protection**: Inertia automatically handles XSRF tokens.
- **CORS**: Strictly configured to allow only known webhook IPs (Flutterwave/Pesapal).

## 7. Code Generation & File Modification Rules (AI Constraint)
The AI assistant **must** adhere to these strict rules:
- **Backend generation**: Always use `php artisan make:model`, `php artisan make:controller`, `php artisan make:migration`, `php artisan make:command`, `php artisan make:job`, `php artisan make:service` (or create services manually in `app/Services`).
- **Middleware**: Create with `php artisan make:middleware`. Register in `bootstrap/app.php` inside `->withMiddleware()` – do this only when explicitly instructed.
- **Enums**: Create `app/Enum/RoleEnum.php` and `app/Enum/PermissionEnum.php` manually. Use PHP 8.1 backed enums mapping strings to Spatie's required names.
- **Frontend UI components**: Always run `npx shadcn@latest add <component>` to install shadcn/ui primitives. Never write raw Radix or complex Tailwind from scratch unless shadcn doesn't provide it.
- **React component naming convention** (strict):
  - **File names must use kebab-case with `.tsx` extension** – e.g., `navbar.tsx`, `sidebar.tsx`, `admin-layout.tsx`, `core/data-table.tsx`.
  - **Exported component names must be PascalCase** – e.g., `export const Navbar = () => { ... }` (not `navbar`). This applies to all custom components you write. (Shadcn components installed via CLI retain their original casing – you are not required to rename them.)
- **Frontend folder structure**:
  - Admin‑specific structural components (admin-layout, navbar, sidebar, footer) must be placed in `resources/js/components/admin/`.
  - All other reusable, non‑admin‑specific components (data-table, search-bar, currency-switcher, pagination-bar, empty-state, trash-badge, cart-indicator, etc.) go into `resources/js/components/core/`.
- **Charts**: Use `shadcn/chart` (Recharts wrapper). Add via `npx shadcn@latest add chart`.
- **PROHIBITED**: Modifying core Laravel installation files (`bootstrap/app.php` (unless explicitly asked), `config/app.php` (unless asked), `routes/web.php` base routes, `Exceptions/Handler.php`) without **explicit user permission**. Always ask first.

## 8. Permissions Seeder – Explicit Format (Strict Rule)
The `PermissionsSeeder` must follow this exact sequence:
1. Create each role using `Role::create(['name' => RoleEnum::Admin->value])` – using the backed enum values.
2. Create each individual permission using `Permission::create(['name' => PermissionEnum::CreateUsers->value])` (all permissions are drawn from a single `PermissionEnum` umbrella).
3. After all roles and permissions exist, sync them using `$adminRole->syncPermissions([PermissionEnum::CreateUsers->value, PermissionEnum::EditProducts->value, ...])`. Do not use `givePermissionTo` one‑by‑one; use the bulk `syncPermissions` method for clarity and performance.

## 9. Deployment Target
- **Hosting**: Hostinger (Linux, PHP 8.2+, PostgreSQL 17) – as selected.
- **Deployment**: Manual Git push or FTP; use `.env` for production.

## 10. Critical Non-Functional Requirements
- **Performance**: Dashboard KPI queries cached via Redis (ttl 5-10 mins).
- **Scalability**: Stateless app; session stored in Redis. Horizon workers scaled separately.
- **Offline Capability**: PWA caches product list and images for browsing (no offline checkout).
- **Currency**: Real-time dual display (USD/UGX). Base currency stored in DB; exchange rate sync job handles conversions.
- **Receipts**: PDF generation must be fast (< 2 seconds). Use queue for email sending.
