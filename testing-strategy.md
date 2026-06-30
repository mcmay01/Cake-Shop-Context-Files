# Testing Strategy – Cake Shop Management System

> **Purpose**: This document defines the testing pyramid, mandatory test cases, database setup, mocking strategies, and CI integration for the project. All tests are written using **Pest** (PHP testing framework) to ensure expressive, maintainable, and fast test suites.

---

## 1. Testing Pyramid (Priorities)

| Level | Scope | Tools | Execution Speed |
|-------|-------|-------|-----------------|
| **Feature Tests** (high priority) | End‑to‑end flows (checkout, webhook, inventory deduction, restore/delete, custom quote conversion). | Pest (Laravel integration) | Fast (uses database transactions) |
| **Unit Tests** (medium priority) | Service classes (`PaymentService`, `TrashManager`, `CartSyncService`, `QuoteService`, `ReceiptService`). | Pest (mocked dependencies) | Very fast (no DB interaction) |
| **Browser Tests** (low priority, optional) | Critical UI interactions (login, add to cart, admin status update). | Laravel Dusk | Slow – use sparingly for v1 |

---

## 2. Test Environment Setup

### 2.1 Database
- Use an **in‑memory SQLite** or a **dedicated test PostgreSQL database**. 
- **Recommendation**: `php artisan migrate:fresh --seed --env=testing` before each test suite run.
- Use `uses()->refreshDatabase()` in Pest test files.

### 2.2 Factories
- Create factories for every model using `php artisan make:factory`.
- Define meaningful default states (e.g., `ProductFactory::withVariants()`).
- Seed a minimal dataset for feature tests (one category, one product with variants, one admin user, one cashier, one customer).

### 2.3 Test Runner
```bash
./vendor/bin/pest                          # runs all tests
./vendor/bin/pest --filter=OrderFlow       # runs specific tests
./vendor/bin/pest --parallel               # runs tests in parallel
```

---

## 3. Mandatory Feature Tests (Critical Paths)

All feature tests reside in `tests/Feature/` and use Pest's `it()` or `test()` functions. Use descriptive test names in present tense.

### 3.1 Order Checkout Flow
- **Test**: `it('processes a successful order checkout')`
  - Steps:
    1. Create a customer user and a product variant with stock.
    2. Submit a valid order (via Inertia or API).
    3. Simulate a successful payment webhook from Flutterwave/Pesapal.
    4. Assert: order status changes to `paid`, variant stock decreases, `OrderConfirmationEmail` is dispatched, and a PDF receipt is attached.
- **Edge case**: `it('fails checkout when stock is insufficient')` – assert error response and no order creation.

### 3.2 Webhook Handling (Idempotency & Failure)
- **Test**: `it('ignores duplicate webhook requests')`
  - Steps: Send the same successful webhook twice. Assert the second is ignored (status remains success, no double inventory deduction).
- **Test**: `it('rejects webhook with invalid signature')`
  - Steps: Send a webhook with a fake signature. Assert 4xx response and no database changes.

### 3.3 Inventory Deduction (Variant Level)
- **Test**: `it('deducts variant stock on payment confirmation')`
  - Steps: After payment success, assert the `product_variants.stock_quantity` decreases by the ordered quantity.
- **Test**: `it('creates inventory movement log on sale')`
  - Steps: Assert that an `InventoryMovement` record is created with the correct `quantity_change` (negative), `reason = 'sale'`, and `reference_type = order`.

### 3.4 Permission Gates (Spatie)
- **Test**: `it('prevents cashier from deleting products')`
  - Steps: Act as a Cashier, attempt DELETE on a product. Assert 403 forbidden.
- **Test**: `it('allows admin to restore items from trash')`
  - Steps: Soft‑delete a product, act as Admin, call restore endpoint. Assert `deleted_at` is null.

### 3.5 Cart Sync (Session → Database)
- **Test**: `it('merges session cart into database on login')`
  - Steps: Add items to session cart (guest). Log in as a user with an existing database cart (different items). Assert both carts merge (quantities summed for duplicates), and session cart is cleared.

### 3.6 Custom Quote Workflow
- **Test**: `it('converts a custom quote to an order when accepted')`
  - Steps: Create a quote request, admin quotes price, customer accepts → assert order is created with correct price and quote status updated to `converted`.
- **Test**: `it('handles quote rejection gracefully')`
  - Steps: Customer declines → quote status = `declined`, no order created.

### 3.7 Receipt Generation
- **Test**: `it('generates PDF receipt after payment success')`
  - Steps: After payment webhook, assert that a PDF file is generated and attached to the email, and the media record exists.

### 3.8 Trash Management (Soft‑Delete & Recovery)
- **Test**: `it('shows soft-deleted items in trash')`
- **Test**: `it('restores items within 30-day window')`
- **Test**: `it('deletes media files on permanent deletion')`

---

## 4. Unit Tests (Services)

Unit tests reside in `tests/Unit/` and focus on isolated service logic.

### 4.1 `TrashManager`
- `it('returns correct deleted count per entity')`
- `it('restores a single item')`
- `it('restores multiple items in bulk')`
- `it('handles missing media gracefully on force delete')`

### 4.2 `PaymentService`
- `it('generates Flutterwave redirect URL')`
- `it('fails Pesapal signature verification with incorrect key')`

### 4.3 `CartSyncService`
- `it('handles empty guest cart on merge')`
- `it('keeps the highest quantity for duplicate variants')`

### 4.4 `QuoteService`
- `it('calculates quote price correctly')`
- `it('sends quote email via queue')`

### 4.5 `ReceiptService`
- `it('generates PDF with correct data')`
- `it('attaches receipt to email')`

---

## 5. Mocking External Dependencies

### 5.1 Payment Gateways
- Do not call real Flutterwave/Pesapal APIs in tests.
- Use Laravel's `Http::fake()` to mock successful and failed responses.

```php
Http::fake([
    'api.flutterwave.com/v3/payments/*' => Http::response(['status' => 'success', 'data' => ['id' => 'txn_123']], 200),
]);
```

### 5.2 Media Conversion
- Mock `GenerateProductThumbnailsJob` to avoid spawning real processes.
- Use `Storage::fake('public')` for media file assertions.

### 5.3 Email Notifications
- Use `Notification::fake()` to assert `OrderConfirmationEmail` was sent, without actually sending it.

---

## 6. Continuous Integration (CI) Integration

### 6.1 GitHub Actions Pipeline (Week 14)
- Steps:
  1. Checkout code.
  2. Install PHP extensions (PostgreSQL, Redis, FFmpeg).
  3. Start PostgreSQL and Redis services.
  4. Run `composer install --no-dev`.
  5. Run `php artisan migrate --env=testing`.
  6. Run `./vendor/bin/pest`.
- **Blocking**: If any test fails, the pipeline must stop the deployment.

### 6.2 Pre‑commit Hooks (Optional)
- Use Laravel Pint or PHPCS to enforce coding standards before tests run.

---

## 7. Testing Checklist (Per Phase)

| Phase | Required Tests |
|-------|----------------|
| Phase 2 (CRUD) | Unit tests for each controller's validation (`ProductRequest`). |
| Phase 4 (Payments) | Feature tests for webhook success/failure and inventory deduction. |
| Phase 6 (Trash) | Feature tests for restore, force‑delete, and 30‑day purge command. |
| Phase 8 (Go‑Live) | Full regression suite (all feature tests must pass). |

---

## 8. Code Coverage Target

- Critical paths: 100% coverage (checkout, payment, inventory, permissions).
- Overall: ≥ 80% coverage.
- Generate coverage report: `./vendor/bin/pest --coverage` (requires Xdebug/PCOV).

---

## 9. Writing Tests – AI Instructions

When generating test code with Pest, the AI must:

1. Use `uses()->refreshDatabase()` in each test file (or in `tests/Pest.php`) to reset the database.
2. Use Pest's expressive top‑level functions: `it()`, `test()`, `beforeEach()`, `afterEach()`.
3. Use descriptive test names in present tense (e.g., `it('processes a payment webhook successfully')`).
4. Assert both expected outcomes (database changes, job dispatching, HTTP status) using `expect()`.
5. Always test permission failures (send 403 for unauthorised users).
6. Use `expect()` for assertions, not `$this->assert*()` methods.

---

## 10. Example Pest Test Skeleton

```php
// tests/Feature/Admin/ProductTest.php

use function Pest\Laravel\{actingAs, delete};

uses()->refreshDatabase();

it('prevents cashier from deleting products', function () {
    $cashier = User::factory()->cashier()->create();
    $product = Product::factory()->create();

    actingAs($cashier)
        ->delete(route('admin.products.destroy', $product))
        ->assertForbidden();

    expect($product->fresh())->not->toBeNull();
});
```

(This is a plain‑text description – the actual implementation will be written by the AI based on this blueprint.)

---

**Last reviewed**: 2026-06-25
**Status**: Ready to implement alongside code generation.
