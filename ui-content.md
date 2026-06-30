# UI Content & Design Specification – Admin Dashboard & Storefront

## Design System (shadcn/ui + Tailwind)

### Core Theme
The visual identity is defined in **`context/theme-design.md`**. This file contains the exact HSL variables (warm coral/cream theme), typography rules, spacing, and accessibility standards.

**Key Tokens**:
- **Primary**: Coral (`12 80% 55%` in HSL).
- **Secondary**: Cream (`30 100% 92%`).
- **Accent**: Gold (`45 90% 60%`).
- **Neutral**: Warm grays.
- **Font**: Inter (default).
- **Border Radius**: 0.5rem (8px).

**AI Rule**: Always use shadcn utility classes (`bg-primary`, `text-muted-foreground`, `border-border`) instead of hardcoded hex values. For any brand-specific element, reference `--primary` or `--accent` via the `hsl(var(--...))` syntax.

> **Full specification**: See `theme-design.md`.

---

### UI Component Generation Workflow (AI Strict Rule)
- **All shadcn primitives** must be installed via `npx shadcn@latest add <component>`.
- After installation, use them as follows:
  - **Admin layout parts** (admin-layout, navbar, sidebar, footer) go into `resources/js/components/admin/` – all file names use **kebab-case `.tsx`** and exported component names must be **PascalCase** (e.g., `navbar.tsx`, `export const Navbar = ...`).
  - **Reusable building blocks** (button, card, table, dialog, form primitives, data-table, search-input, currency-switcher, pagination-bar, empty-state, trash-badge, etc.) go into `resources/js/components/core/` – also kebab-case `.tsx` (e.g., `data-table.tsx`, `export const DataTable = ...`).
  - **Inertia pages** live in `resources/js/Pages/` – page file names must use kebab-case `.tsx` (e.g., `dashboard.tsx`, `products.tsx`). They import from both `../components/admin` and `../components/core`.
- **Charts**: Must use `shadcn/chart` (wrapper over Recharts). Install with `npx shadcn@latest add chart`. Use `<ChartContainer />`, `<ChartTooltip />` inside page components (which import from `core` if you wrap them).

### Layout Structure
```
+-------------------------------------------------+
|  Sidebar (Collapsible)  |  Top Header Bar       |
|  - Logo (Cake icon)    |  - Search Bar          |
|  - Dashboard           |  - Currency Switcher   |
|  - Products            |  - Notifications       |
|  - Orders              |  - User Menu           |
|  - Custom Quotes       +-------------------------+
|  - Inventory           |  Main Content Area      |
|  - Payments            |  (Page-specific)        |
|  - Finances            |                         |
|  - Customers           |                         |
|  - Messaging           |                         |
|  - Staff               |                         |
|  - Reports             |                         |
|  - Trash (Badge)       |                         |
|  - Settings            |                         |
+-------------------------------------------------+
```
All structural elements (sidebar, header) are built inside `components/admin/` and use core primitives from `components/core/`. All component references in the sidebar/header must use PascalCase imports from kebab-case `.tsx` files (e.g., `import { Navbar } from '@/components/admin/navbar'`).

---

## 1. Admin Dashboard (`/admin/dashboard`)

**Content**:
- **KPI Row** (4 cards): Revenue (Today), Orders, Low-Stock, New Customers.
- **Charts Row** (2 columns):
  - Left: Revenue Trend (Area chart – shadcn/chart).
  - Right: Sales by Payment Method (Donut chart – shadcn/chart).
- **Bottom Row** (2 columns):
  - Left: Top 5 Cakes by Revenue (Horizontal bar – shadcn/chart).
  - Right: Recent Orders (shadcn `<Table>` with Status Badges).
- **Quick Actions**: Floating toolbar with shadcn `<Button>` components.

## 2. Product Management (`/admin/products`)

**Components**: shadcn `<Table>`, `<Dialog>` (for create/edit), `<Select>` (filters), `<Input>` (search), `<Tabs>` (inside modal for General/Attributes-Variants/Media/SEO).
- **Variant builder**: Custom React component stored in `core` that generates all attribute combinations and allows per‑variant SKU, price, stock override.
- Media upload: Dropzone integrated with Spatie, displayed in shadcn `<Card>`.

## 3. Order Management (`/admin/orders`)

**Components**: `<Table>`, `<Badge>` (status), `<DropdownMenu>` (status update), `<Dialog>` (refund modal).
- **Order Detail**: `<Stepper>` (custom or shadcn vertical timeline) and `<ScrollArea>` for chat box. Show receipt download button.

## 4. Custom Quote Management (`/admin/quotes`)

**Components**: `<Table>`, `<Badge>` (status), `<Dialog>` (view/quote), `<Textarea>` for admin notes.
- Detail view shows customer info, design description, uploaded image (Spatie media), and a form to set quoted price.

## 5. Inventory Management (`/admin/inventory`)

**Components**: `<Table>` (variant‑level stock), `<Alert>` (low‑stock warning), `<Dialog>` (adjustment form).

## 6. Finance (Expenses & Incomes)

**Components**: `<Table>`, `<Dialog>` (create), `<Card>` (summary totals).

## 7. Customer Management (`/admin/customers`)

**Components**: `<Table>`, `<Badge>` (opt‑in), `<Dialog>` (tag editor).

## 8. Trash Management (`/admin/trash`)

**Components**: `<Card>` (dashboard grid), `<Table>` (entity list), `<AlertDialog>` (dangerous actions – empty trash / force delete), `<Checkbox>` (bulk selection).

## 9. Reports Center (`/admin/reports`)

**Components**: `<Tabs>` (4 reports), `<Chart>` (bar/line/pie via shadcn/chart), `<Table>` (raw data), `<Button>` (export CSV/PDF).

## 10. Messaging (`/admin/messages`)

**Components**: `<Card>` (contact list), `<ScrollArea>` (chat log), `<Input>` + `<Button>` (send message).

## 11. Cart & Checkout (Public)
- **Cart Page**: Displays cart items with variant details (size/flavor), quantity adjusters, line totals, and grand total in both currencies. Shows a "Merge" notice if session cart is syncing to database after login (handled automatically).
- **Cart Indicator** (global header): Shows item count badge. Click to open a dropdown or slide‑over with quick cart summary.

## 12. Contact / Feedback (Public & Admin)
- **Public Form**: Simple page with fields: Name, Email, Phone (optional), Subject, Message. Stores to `contact_submissions` with status = `pending`.
- **Admin Panel**: Table view of all submissions with columns: ID, Name, Email, Subject, Status, Created At, Actions.
  - Status dropdown (pending, in_progress, resolved, archived) – updates via AJAX.
  - Detail modal showing full message and reply field.

## 13. Custom Quote Request (Public)
- **Public Form**: Fields: Email, Phone, Occasion, Size (dropdown), Flavor (dropdown), Frosting (dropdown), Design Description (textarea), Image Upload (file input). Stores to `custom_quotes` with status = `pending`.
- **Confirmation**: Thank‑you page with quote reference number.

## 14. Terms of Service (Public & Admin)
- **Public Page**: Displays the currently active TOS (where `is_active = true`). Shows version number, title, full content, and published date.
- **Admin Management**:
  - Index page: Table of all TOS versions (id, version, title, is_active, published_at, created_at).
  - Create form: version (string, e.g., "1.0", "1.1"), title, content (rich text editor), and a checkbox "Publish now" (sets `is_active = true` and deactivates all others).
  - Edit allowed only for draft/unpublished versions (once published, read-only).

## 15. Customer-Facing Storefront (PWA)

**Components**: `<Input>` (search), `<Select>` (sort/filter), `<Card>` (product grid), `<Drawer>` (cart slide‑over), `<Button>` (add to cart/checkout).

---

## Responsive Breakpoints
- **Mobile** (< 768px): Sidebar collapses to bottom navigation or hamburger menu. Tables become scrollable horizontally.
- **Tablet** (768-1024px): Sidebar is collapsible, cards stack in 2 columns.
- **Desktop** (> 1024px): Full layout with persistent sidebar.
