# Business Rules – Cake Shop Management System

> **Purpose**: This document defines all calculations, state transitions, and operational rules that drive the application logic. It serves as the authoritative source for financial formulas, order lifecycle, custom quotes, and inventory forecasting – ensuring the AI implements them correctly without guesswork.

---

## 1. Profit Margin Calculation

**Formula**:
```
Profit Margin (%) = (Total Revenue - Cost of Goods Sold - Operating Expenses) / Total Revenue × 100
```

**Implementation Notes**:
- **Total Revenue** = Sum of `order_items.line_total_usd` (or `line_total_ugx`) for all orders with `status` in `paid`, `baking`, `ready`, `collected` within the period.
- **Cost of Goods Sold (COGS)** = Sum of `product_variants.cost_price_usd` (or `cost_price_ugx`) × `order_items.quantity` for the same orders. (Note: we need to add `cost_price_usd/ugx` to variants – currently in schema; they are included.)
- **Operating Expenses** = Sum of `expenses.amount_usd` (or `expenses.amount_ugx`) for the same period (all expense categories included).
- **Period**: Monthly reports run for the full calendar month; weekly reports run for the last 7 days.

**Caching**:
- Monthly profit margin is computed by the `GenerateWeeklyReports` job and cached for 7 days.
- Cache key: `profit_margin_{year}_{month}`.

---

## 2. Customer Lifetime Value (CLV)

**Formula**:
```
CLV = Average Order Value × Purchase Frequency × Customer Lifespan (in months)
```

**Implementation Notes**:
- **Average Order Value (AOV)** = Total revenue from all orders / Total number of orders (for that customer).
- **Purchase Frequency** = Total orders / Customer age (in months, from first order to last order).
- **Customer Lifespan** = 12 months (default) – can be adjusted via config in future.
- **Fallback**: If a customer has only 1 order, CLV = AOV.

**Caching**:
- CLV is computed weekly and stored in the `customer_contacts.total_spent_usd/ugx` column (cached per customer).
- The weekly CLV report aggregates all customers and stores the result in the `reports` table (or cache).

---

## 3. Low-Stock Forecast

**Formula**:
```
Days Until Out-of-Stock = Current Stock / (Average Daily Sales over last 30 days)
```

**Implementation Notes**:
- **Current Stock** = `product_variants.stock_quantity`.
- **Average Daily Sales** = (Total quantity sold in last 30 days) / 30.
- If average daily sales = 0, forecast = `NULL` (infinite stock).
- Threshold for alert: Days until out-of-stock < 7 days → **critical**. < 14 days → **warning**.

**Caching**:
- Forecast is recomputed weekly by the `GenerateWeeklyReports` job.
- Stored in cache key: `low_stock_forecast_{week_start_date}`.

---

## 4. Cart Total Calculation

**Formula**:
```
Cart Total (USD) = SUM(quantity × unit_price_usd - discount_applied_usd) + tax_usd
Cart Total (UGX) = SUM(quantity × unit_price_ugx - discount_applied_ugx) + tax_ugx
```

**Implementation Notes**:
- `unit_price` is taken from the `product_variants` table at the time the item is added to the cart (snapshot).
- If a variant has a `price_override_usd` (not null), use that; otherwise fall back to `products.base_price_usd`.
- Discounts are applied per line item (line‑level) – not yet supported at cart‑level in v1.
- Tax is calculated as a flat percentage (e.g., 0% for v1 – but configurable via `shop_settings` in future).
- The `cart_items.line_total_usd/ugx` is computed and stored in the `cart_items` table for history.

---

## 5. Order Status Transition Matrix

| Current Status | Allowed Next Statuses | Conditions / Notes |
|----------------|----------------------|--------------------|
| `pending` | `paid`, `cancelled` | `paid` only on successful webhook; `cancelled` by admin or customer (if not yet paid). |
| `paid` | `baking`, `refunded`, `cancelled` | `baking` marks the order as in production; `refunded` requires admin action; `cancelled` only if no payment captured (rare). |
| `baking` | `ready`, `refunded` | `ready` when cake is finished; `refunded` only if something goes wrong. |
| `ready` | `collected`, `refunded` | `collected` after customer picks up (or delivery confirmed). |
| `collected` | `refunded` | Only refunds allowed after collection (e.g., defect). |
| `cancelled` | No further changes | Terminal state. |
| `refunded` | No further changes | Terminal state. |

**Enforcement**:
- Status transitions must be validated in the `OrderController` or a dedicated `OrderStateMachine` service.
- Invalid transitions must return a `422` error with a clear message: *"Order status cannot be changed from X to Y."*

---

## 6. Currency Conversion & Exchange Rate Locking

**Rule**:
- All prices are stored in **both** `USD` and `UGX` columns at the time of order creation or product creation.
- No live exchange rate conversion is applied to historical orders – the snapshot is stored.
- **Order placement**: The system fetches the latest exchange rate from `exchange_rates` table where `base_currency_id = (base currency)` and `target_currency_id = (order currency)`, and stores `exchange_rate_to_base` on the order.
- **Admin UI**: Displays prices in both currencies side‑by‑side (e.g., `$10.00 / UGX 35,000`).
- **Exchange Rate Sync**: A scheduled job (`SyncExchangeRates`) runs daily at 00:00 to fetch the current USD/UGX rate from a free API (e.g., ExchangeRate-API) and stores it in `exchange_rates` table.

---

## 7. Custom Quote Workflow

**Flow**:
1. Customer submits quote request with: email, phone, occasion, size, flavor, frosting, design description, optional image upload.
2. Status = `pending`.
3. Admin reviews, sets `quoted_price_usd/ugx`, adds `admin_notes`, changes status to `quoted`.
4. System sends email to customer with quote details (via queue job `SendQuoteEmail`).
5. Customer can accept the quote → triggers conversion: creates an order with the quoted price, status `pending`; updates `custom_quotes.status = 'converted'` and sets `converted_order_id`.
6. Customer can decline → status = `declined`.
7. If no action within 7 days, admin can archive (soft‑delete).

---

## 8. Discount Application (v1)

- Discounts are **line‑item‑only** – applied per `order_item`.
- Discount amount is stored in `discount_applied_usd` and `discount_applied_ugx`.
- Discount reason (e.g., "seasonal sale", "bulk discount") is stored in a separate `discount_reason` column (nullable text) on the `order_items` table.
- Discounts are manually entered by admin/cashier at order creation – no automatic coupon system in v1.

---

## 9. Tax Calculation (v1)

- **Tax is 0%** for v1 – the `tax_usd` and `tax_ugx` columns are set to `0` and hidden from the UI.
- The columns are retained for future tax support (e.g., VAT).

---

## 10. Product Attribute & Variant Generation

**Rule**: When a product has multiple attributes (e.g., Size and Flavor), the system must generate **all possible combinations** as separate `product_variants`.

**Example**:
- Attributes: Size (6", 8", 10"), Flavor (Chocolate, Vanilla, Red Velvet)
- Generated variants: 6"-Chocolate, 6"-Vanilla, 6"-Red Velvet, 8"-Chocolate, etc.

**Implementation**:
- Use a `VariantGeneratorService` that takes an array of attribute option IDs and generates the Cartesian product.
- Each variant gets a unique `sku` (e.g., `product-sku-6-CHOCOLATE`).
- Admin can override stock/price per variant after generation.

---

## 11. Receipt Generation

- On payment success, `ReceiptService` generates a PDF using `barryvdh/laravel-dompdf`.
- Receipt includes:
  - Shop name and address (from `shop_settings` or config).
  - Order number, date, customer name, phone.
  - List of items with variant attributes (size/flavor).
  - Totals (subtotal, tax, discount, shipping, grand total) in both currencies.
  - Payment reference and gateway used.
  - QR code encoding the order number (for quick lookup).
- The receipt is attached to the confirmation email (queued) and stored in the `media` table (Spatie) for admin download.

---

## 12. WhatsApp Integration (Optional)

- In the order confirmation email and customer dashboard, include a `wa.me` link with pre‑filled order ID: `https://wa.me/256XXXXXXXX?text=My%20order%20%23{order_number}`.
- Full WhatsApp API integration (sending status updates) is out of scope for v1 but can be added later using Twilio or WhatsApp Cloud API.

---

## 13. Contact Submission Status Flow

| Status | Description | Next Allowed |
|--------|-------------|--------------|
| `pending` | New submission, not yet reviewed. | `in_progress`, `archived` |
| `in_progress` | Admin is handling it. | `resolved`, `archived` |
| `resolved` | Issue resolved. | `archived` (final) |
| `archived` | Closed / no further action. | No changes |

**Enforcement**: No automated transitions – all changes are manual via admin UI.

---

## 14. Terms of Service Versioning

- Only **one** `terms` record can have `is_active = true` at any time.
- When a new version is published, the previous active version is automatically set to `is_active = false`.
- Old versions are retained for historical reference (never deleted, only soft‑deleted).

---

**Last reviewed**: 2026-06-25
**Status**: Ready for implementation.
