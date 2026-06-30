# Context Files – Cake Shop Management System

All architectural decisions, development rules, UI specifications, API workflows, business logic, error handling, and design tokens are now permanently captured in the structured, modular files within this `/context/` folder.

- **Do not** use the old prompt file for code generation.
- **Always** reference the files in `/context/` as the single source of truth.
- Only `changelog.md` will be updated regularly; other files change only when a major architectural decision is made.

---

## Files Index

| File                      | Purpose                                                                                                                                                                                                                                                                                  |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `architecture-context.md` | High‑level system architecture, data flows, service layers, queue setup, security middleware, and strict AI code‑generation rules (including React naming and folder conventions).                                                                                                       |
| `project-overview.md`     | Executive summary, user personas, scope (in/out), key constraints, entity relationships, tech stack rationale, and frontend code organization.                                                                                                                                           |
| `database-schema.md`      | **Complete authoritative blueprint** for all 23 database tables. Includes a Mermaid ER diagram, migration execution order, and detailed field‑by‑field definitions (types, nullability, defaults, indexes, foreign keys). This is the **single source of truth** for the data model.     |
| `business-rules.md`       | Defines all calculations (profit margin, CLV, low‑stock forecast, cart totals), order status transition matrix, currency handling, discount/tax rules, attribute/variant generation, custom quote logic, and receipt generation. Removes ambiguity from financial and operational logic. |
| `error-handling.md`       | Standardised JSON error responses, HTTP status mapping, logging levels, user‑facing message templates, and webhook‑specific error handling. Ensures consistent, secure, and debuggable error responses across the entire system.                                                         |
| `theme-design.md`         | Defines the exact visual identity – warm coral/cream theme, HSL variables, typography, spacing, border radius, and accessibility standards. Ensures consistent brand colours across all components without hardcoded hex values.                                                         |
| `testing-strategy.md`     | Defines the testing pyramid (Pest), mandatory test cases, database setup, mocking strategies, and CI integration. Ensures AI‑generated code is accompanied by reliable, maintainable tests.                                                                                              |
| `changelog.md`            | Tracks project milestones, completed deliverables, and significant changes over time. Serves as both a progress tracker and an audit trail for architectural decisions. **This is the only file that is updated regularly** to reflect actual development progress.                      |
| `ui-content.md`           | Detailed UI specifications for every admin and public page, shadcn component usage, layout structure, and responsive breakpoints. References `theme-design.md` for colour tokens.                                                                                                        |
| `api-workflow-rules.md`   | API contracts for Inertia, webhooks, AJAX bulk actions, authentication/authorization rules, rate limiting, CORS, and entity‑specific endpoints (cart sync, contacts, terms).                                                                                                             |

## How to Use These Files

- **For human developers**: Read all files before starting any new feature to ensure consistency.
- **For AI assistants**: When generating code, always reference these files first. Adhere strictly to the naming conventions, folder structures, and permission formats defined herein. In particular:
    - Read `database-schema.md` before writing any migration or model.
    - Read `business-rules.md` before implementing any calculation or state transition.
    - Read `error-handling.md` before writing any exception or response logic.
    - Read `theme-design.md` before generating any frontend component.
    - Read `testing-strategy.md` before generating tests.
- **For updates**: Only `changelog.md` should be updated regularly (mark completed tasks and log changes). If you change a core architectural decision, update the relevant file and document the change clearly in `changelog.md`.

## Important Rules (from `architecture-context.md`)

- All custom React components must use **kebab-case `.tsx` file names and PascalCase exported names** (e.g., `navbar.tsx`, `admin-layout.tsx`, `export const Navbar`).
- Admin‑layout components go in `components/admin/`; reusable primitives go in `components/core/`.
- Backend code must be generated with `php artisan make:*` commands.
- Middleware must be created with `php artisan make:middleware` and registered in `bootstrap/app.php` via `->withMiddleware()`.
- All Spatie roles/permissions are defined as PHP Enums in `app/Enum/` and seeded with the explicit `syncPermissions` format.
- The complete database schema is documented in `database-schema.md` – always refer to it when creating models or queries.
- All business calculations and state transitions are defined in `business-rules.md` – implement them exactly as specified.
- All error responses must follow the structure in `error-handling.md` – never expose stack traces or raw SQL errors.
- All UI colours must use the HSL variables from `theme-design.md` – never hardcode hex values.
- The testing strategy is documented in `testing-strategy.md` – ensure tests are written for all critical paths using Pest.

---

**Last reviewed**: 2026-06-25
**Project status**: Active development – see `changelog.md` for next steps.
