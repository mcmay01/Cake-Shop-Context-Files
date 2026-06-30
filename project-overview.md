# Project Overview – Cake Shop Management System

## Executive Summary
A comprehensive web application built for a cake shop to manage daily operations: product catalog with variants (size, flavor, frosting), order processing (standard & custom), payments (Flutterwave/Pesapal), inventory, staff roles, expense/income tracking, customer CRM, in-app messaging, customer feedback, versioned Terms of Service, and PDF receipts. Delivered as a professional PWA with dual-currency (USD/UGX) support, built on **Laravel 13**, **Inertia.js**, and **React 19** with **PostgreSQL 17**.

## Core Problem Statement
The cake shop currently relies on phone orders, manual inventory tracking, and spreadsheets, leading to missed orders, stock mismanagement, and inefficient custom quotation. This project unifies all workflows into a single, real-time dashboard.

## Primary End-Users (Personas)
| Role | Key Daily Actions | Permissions Level |
|------|-------------------|-------------------|
| **Admin** | Oversee dashboard KPI, approve refunds, manage staff, issue TOS versions, view feedback. | Full system access (except server config). |
| **Cashier** | Create customer orders (checkout), process walk-in payments, view low-stock. | Create orders, view products, process payments (no product/finance edit). |
| **Inventory Manager** | Update stock (receive shipments), mark items low-stock, generate low-stock forecast. | Adjust inventory, view products, view reports. |
| **Customer** | Browse products (offline via PWA), place orders, chat with shop, view order history, submit feedback. | Create orders, view own history, send messages, submit contact/feedback forms. |

## Scope Breakdown

### In-Scope
- Laravel 13 + Inertia + React 19 + PostgreSQL 17.
- Role-based access via Spatie Permissions, driven by **PHP Enums** (`RoleEnum`, `PermissionEnum` in `app/Enum/`).
- Cart system: session-based for guests, database-persisted for logged-in users, with automatic session-to-database sync on login.
- Product Catalog with **relational attributes and variants** (attributes: Size, Flavor, Frosting; options; variants; pivot table – stock and price tracked per variant).
- Homepage Product Feed + Search/Filter.
- Order Lifecycle (Pending → Paid → Baking → Ready → Collected / Cancelled / Refunded).
- Dual Payment Gateways (Flutterwave + Pesapal - redirect).
- Inventory Management (movement history by variant, low-stock alerts).
- Financial Tracking (Expenses & Incomes with receipt attachments).
- Customer CRM (contacts, tags, marketing opt-in, total spend cache).
- In-App Messaging (Customer ↔ Admin/Staff).
- Contact / Feedback form (submissions stored in `contact_submissions` table with status tracking: pending, in_progress, resolved, archived).
- Versioned Terms of Service (`terms` table with `version` column, `is_active` flag, and `published_at` – admin can create new versions, only one active at a time).
- PWA (offline product browsing).
- 4 Core Reports (Daily sales by payment method, Monthly profit margin, Low-stock forecast, CLV).
- Trash Management (restore/force-delete with 30-day soft-delete retention).
- Professional Admin Dashboard (shadcn/ui + shadcn/chart).
- Dual-currency support (USD/UGX) with exchange rate snapshot per order.
- **Custom Quote System**: Customers can request custom cakes (size, flavor, design upload). Admin reviews, quotes a price, and converts to order upon customer acceptance.
- **PDF Receipts**: Automatically generated and emailed on payment confirmation; downloadable from admin and customer portal.
- **Optional WhatsApp Integration**: A `wa.me` link with order ID is included in order confirmation; full API integration can be added later.

### Out-of-Scope (v1)
- Native Mobile Apps (iOS/Android) – PWA is sufficient.
- Multi-warehouse / Multi-store support (single shop only).
- Full-fledged Accounting (double-entry ledger) – only expense/income tracking.
- Third-party logistics/shipping carrier APIs.
- Email/SMS marketing campaign automation – only contact storage + manual export.
- Hardware integration (receipt printers, barcode scanners).
- Automated WhatsApp messaging – only click-to-chat link for now.

## Key Constraints (Non-Negotiable)
1. **Timeline**: Go-live in 3 months (12 weeks) – solo developer + AI.
2. **Budget**: Hostinger VPS (budget-friendly).
3. **Responsive**: 100% mobile-first, touch-friendly UI (Staff use tablets/phones).
4. **Currency**: Real-time dual display (USD/UGX). Base price stored in both columns; order snapshots lock exchange rate.
5. **PWA**: Must install on phones and cache product data for offline store browsing.
6. **Data Integrity**: Soft-delete all records; 30-day recovery grace period; permanent deletion logs.

## Success Metrics
- **Staff**: Can create an order from cart to payment confirmation in under 2 minutes.
- **Admin**: Can view real-time profit margin without manual Excel calculations.
- **Inventory**: Low-stock alert triggers before stock hits zero (forecast accuracy >90%).
- **Reliability**: Payment webhooks processed within 5 seconds; zero double-inventory deductions.
- **Cart sync**: Session cart seamlessly merges into database cart on login without duplicate items.
- **Custom quotes**: Admin can generate a quote within 4 hours (target).

## Key Entity Relationships (Simplified)
- `Users` → `Orders` (one-to-many).
- `Users` → `Carts` (one-to-one active cart).
- `Carts` → `CartItems` (line items referencing `product_variants`).
- `Orders` → `OrderItems` (one-to-many) → `ProductVariants`.
- `ProductVariants` → `Products` (belongs to) and `ProductVariantAttributeValues` (many-to-many via pivot).
- `Products` → `Categories` (belongs to).
- `Orders` → `Payments` (one-to-one).
- `ProductVariants` → `InventoryMovements` (one-to-many).
- `Users` → `Expenses/Incomes` (one-to-many).
- `Users` ↔ `Messages` (sender/recipient).
- `Users` → `ContactSubmissions` (one-to-many, nullable user_id if guest submits).
- `Terms` – standalone versioned table.
- `CustomQuotes` – linked to `orders` when converted.

## Default Tech Stack Rationale
| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Laravel 13 | Rich ecosystem, Eloquent ORM, built-in queue, robust auth. |
| Frontend | React 19 + Inertia | SPA feel without API boilerplate; server-side routing. Uses React 19's compiler-ready features. |
| Database | PostgreSQL 17 | JSONB for SEO/addresses, ACID for financials, robust indexing. |
| Queue | Redis + Horizon | Reliable job processing (thumbnails, emails, reports). |
| Payments | Flutterwave/Pesapal | Native UGX support, mobile money, redirect reduces PCI scope. |
| UI | shadcn/ui + Tailwind | Accessible, professional, highly customizable, React-first. Installed via `npx shadcn@latest add`. |
| Charts | shadcn/chart (Recharts wrapper) | Declarative, responsive, consistent with shadcn design system. |
| Media | Spatie MediaLibrary | Handles image conversion seamlessly. |
| PDF | barryvdh/laravel-dompdf | Lightweight, Blade-based PDF generation for receipts. |
| Permissions | Spatie Permission | Granular role-based access control. |
| Query Builder | spatie/laravel-query-builder | Simplifies filtering/sorting for admin tables. |
| Documentation | All files in `/context/` | Authoritative blueprints for data model, logic, errors, design, and testing – used by developers and AI to generate correct, consistent, and secure code. |

## Frontend Code Organization
- `resources/js/components/admin/` – Admin layout shells: `admin-layout.tsx`, `navbar.tsx`, `sidebar.tsx`, `footer.tsx`.
- `resources/js/components/core/` – Reusable primitives and business‑agnostic components: `data-table.tsx`, `search-input.tsx`, `currency-switcher.tsx`, `pagination-bar.tsx`, `empty-state.tsx`, `trash-badge.tsx`, `cart-indicator.tsx`, and any shadcn wrappers you extend.
- `resources/js/Pages/` – Inertia page components (dashboard, products, orders, cart, checkout, contact, terms, custom-quote, etc.) that import from both `../components/admin` and `../components/core`.
