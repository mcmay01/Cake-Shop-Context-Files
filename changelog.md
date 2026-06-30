# Changelog – Cake Shop Management System

> **Purpose**: This document tracks project milestones, completed deliverables, and significant changes over the development lifecycle. It serves as both a progress tracker and an audit trail for architectural decisions.  
> **Update frequency**: Update this file regularly (at least weekly) to reflect completed tasks, blockers, and any deviations from the original plan.

---

## Current Status (as of last update)

- **Phase**: Phase 1 – Foundation
- **Overall Progress**: 0%
- **Next Milestone**: Create Enums, PermissionsSeeder, and 23 database migrations

---

## Roadmap – 12‑Week Execution Plan (3 Months)

### Phase 1: Foundation, Enums & Folder Setup (Weeks 1–2)

**Goal**: Complete database schema, Spatie Enums, shadcn base components, and initial folder structure.

- [ ] Manually create folders: `app/Enum/`, `resources/js/components/admin/`, `resources/js/components/core/`.
- [ ] Backend – Enums & Permissions:
  - [ ] Create `app/Enum/RoleEnum.php`.
  - [ ] Create `app/Enum/PermissionEnum.php`.
  - [ ] Write `PermissionsSeeder` using explicit `syncPermissions` format.
- [ ] Backend – Models & Migrations (all 23 tables as per `database-schema.md`).
- [ ] Frontend – Install shadcn primitives (`button`, `card`, `table`, `dialog`, `dropdown-menu`, `form`, `input`, `select`, `tabs`, `alert`, `toast`, `pagination`, `breadcrumb`, `checkbox`, `radio-group`, `chart`, `alert-dialog`, `drawer`, `scroll-area`, `badge`).
- [ ] Frontend – Admin Shell: `admin-layout.tsx`, `navbar.tsx`, `sidebar.tsx`, `footer.tsx` (kebab-case `.tsx` naming).

---

### Phase 2: Core CRUD & Admin Pages (Weeks 3–4)

**Goal**: Product, Staff, Expenses, Incomes, Terms, and Contact submissions CRUD fully working.

- [ ] `ProductController` + `ProductRequest` – with Inertia rendering and variant matrix builder.
- [ ] `StaffController` – CRUD with role assignment.
- [ ] `FinanceController` – for Expenses & Incomes.
- [ ] `TermsController` – versioned TOS management.
- [ ] `ContactController` – view and update status for contact submissions.
- [ ] Admin page components: `dashboard.tsx`, `products.tsx`, `orders.tsx`, etc. (kebab-case `.tsx` filenames).

---

### Phase 3: Customer Storefront, Cart & Checkout (Weeks 5–6)

**Goal**: Public product pages, cart sync, and checkout preparation.

- [ ] `HomeController` – homepage product feed.
- [ ] Product detail page – variant selector (size/flavor/frosting) with live stock/price updates.
- [ ] Cart logic: session storage for guests, database storage for logged‑in users.
- [ ] `CartSyncService` – merges session cart into database cart upon login.
- [ ] Cart page UI (items, totals, clear cart, update quantities).
- [ ] Checkout form (shadcn `<Form>` + Zod validation).
- [ ] Contact / Feedback page (public form – stores to `contact_submissions`).
- [ ] Terms of Service page (displays active version).
- [ ] Custom Quote request page (public form with image upload).

---

### Phase 4: Payment Integration & Order Lifecycle (Weeks 7–8)

**Goal**: Flutterwave/Pesapal integration, receipts, and order admin.

- [ ] `PaymentService` (manual service class).
- [ ] `Api/WebhookController` – signature verification for both gateways.
- [ ] `DeductInventoryJob` and `SendOrderConfirmationEmailJob`.
- [ ] `ReceiptService` – generate PDF and attach to email.
- [ ] Order Management admin pages (table + detail with timeline, status transitions, receipt download).
- [ ] Custom Quote admin pages (list, detail with quote form, accept/decline, convert to order).

---

### Phase 5: Messaging, PWA & Reporting (Weeks 9–10)

**Goal**: Reports and offline capabilities.

- [ ] `Admin/MessageController` – chat endpoints (polling).
- [ ] PWA manifest + Workbox (via `vite-plugin-pwa` or manual).
- [ ] `GenerateWeeklyReports` command – schedules report caching.
- [ ] Four report pages using `shadcn/chart` (daily sales, profit margin, low‑stock forecast, CLV).

---

### Phase 6: Trash Management & Hardening (Weeks 11–12)

**Goal**: Recycle bin and testing.

- [ ] `Admin/TrashController` – using `TrashManager` service.
- [ ] Trash UI (dashboard grid + entity tables with restore/force‑delete).
- [ ] `PermanentDeleteSoftDeleted` command – scheduled daily.
- [ ] Feature tests for critical paths (`OrderFlowTest`, `PermissionTest`, `TrashTest`, `QuoteTest`).
- [ ] Full regression testing and bug fixing.
- [ ] **Go‑Live** (end of Week 12).

---

## Change Log (Version History)

| Date | Version | Author | Description of Change |
|------|---------|--------|------------------------|
| 2026-06-25 | 1.0.0 | System | Initial project scope and roadmap defined. |
| 2026-06-25 | 1.1.0 | System | Created all 11 context files in `/context/` directory. |
| 2026-06-25 | 1.2.0 | System | Added `database-schema.md` (23 tables), `business-rules.md`, `error-handling.md`, `theme-design.md`, `testing-strategy.md`. |

---

## Blocker Log

| Date | Blocker | Impact | Mitigation |
|------|---------|--------|------------|
|      |         |        |            |

---

## Critical AI Rules (Reminder)

1. Backend: always `php artisan make:*`.
2. Middleware: create with `make:middleware`, register in `bootstrap/app.php`.
3. Frontend: `npx shadcn@latest add`; kebab-case `.tsx` file names for custom components.
4. Core files (`bootstrap/app.php`, `config/app.php`, etc.) – never modify without explicit permission.
5. Enums: stored in `app/Enum/`; seeder uses explicit `syncPermissions`.
6. Route middleware: `->middleware(['auth', 'role:admin|cashier|inventory_manager'])`.
7. Context files: always read `/context/` before generating code.
8. Business logic: follow `business-rules.md` exactly for calculations and state transitions.
9. Error responses: follow `error-handling.md` structure – never expose stack traces.
10. Design tokens: use HSL variables from `theme-design.md` – never hardcode hex values.

---

**Next scheduled update**: After Phase 1 completion
