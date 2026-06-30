# Database Schema – Cake Shop Management System

> **Purpose**: This document serves as the authoritative blueprint for the database structure. It is used by developers and AI assistants to understand tables, relationships, indexes, and constraints without parsing raw migration code.  
> **Last updated**: 2026-06-25

---

## 1. Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    categories ||--o{ products : "belongs to"
    products ||--o{ product_variants : "has many"
    product_attributes ||--o{ attribute_options : "has many"
    product_variants }o--|| product_attributes : "via pivot"
    users ||--o{ orders : "places"
    users ||--o{ expenses : "records"
    users ||--o{ incomes : "records"
    users ||--o{ messages : "sends/receives"
    users ||--o{ contact_submissions : "submits"
    users ||--o| customer_contacts : "has one"
    product_variants ||--o{ inventory_movements : "tracks stock"
    product_variants ||--o{ cart_items : "added to cart"
    product_variants ||--o{ order_items : "ordered"
    carts ||--o{ cart_items : "contains"
    orders ||--o{ order_items : "has line items"
    orders ||--o| payments : "has one payment"
    orders ||--o{ messages : "optional context"
    users ||--o{ custom_quotes : "requests"
    custom_quotes ||--o| orders : "converts to"
    orders ||--o| receipt : "has one"
```

---

## 2. Migration Execution Order

Run migrations in this sequence to avoid foreign key conflicts:

1. categories
2. products
3. product_attributes
4. attribute_options
5. product_variants
6. product_variant_attribute_values (pivot)
7. carts
8. cart_items
9. inventory_movements
10. orders
11. order_items
12. payments
13. expenses
14. incomes
15. customer_contacts
16. messages
17. contact_submissions
18. terms
19. custom_quotes
20. receipt (if stored separately, or embed in orders)
21. currencies
22. exchange_rates
23. shop_settings

Note: Spatie package migrations (permissions, roles, media, activity_log) are published separately and should be run before custom migrations if you reference them as foreign keys (though custom tables do not directly FK to Spatie tables). It is safe to run Spatie migrations first.

---

## 3. Table Definitions

### 3.1 `categories` (self‑referential)

| Field       | Type         | Nullable | Default        | Indexes | Foreign Key                        |
| ----------- | ------------ | -------- | -------------- | ------- | ---------------------------------- |
| id          | bigint       | No       | Auto‑increment | Primary | –                                  |
| name        | varchar(100) | No       | –              | –       | –                                  |
| slug        | varchar(120) | No       | –              | Unique  | –                                  |
| parent_id   | bigint       | Yes      | NULL           | Indexed | categories.id (restrict on delete) |
| description | text         | Yes      | NULL           | –       | –                                  |
| is_active   | boolean      | No       | true           | –       | –                                  |
| deleted_at  | timestamp    | Yes      | NULL           | Indexed | –                                  |
| timestamps  | –            | –        | –              | –       | –                                  |

### 3.2 `products`

| Field           | Type          | Nullable | Default        | Indexes | Foreign Key                    |
| --------------- | ------------- | -------- | -------------- | ------- | ------------------------------ |
| id              | bigint        | No       | Auto‑increment | Primary | –                              |
| category_id     | bigint        | Yes      | NULL           | Indexed | categories.id (null on delete) |
| name            | varchar(255)  | No       | –              | –       | –                              |
| slug            | varchar(280)  | No       | –              | Unique  | –                              |
| description     | text          | Yes      | NULL           | –       | –                              |
| base_price_usd  | decimal(10,2) | No       | –              | –       | –                              |
| base_price_ugx  | decimal(10,0) | No       | –              | –       | –                              |
| price_currency  | char(3)       | No       | 'UGX'          | –       | –                              |
| is_active       | boolean       | No       | true           | –       | –                              |
| seo_title       | varchar(255)  | Yes      | NULL           | –       | –                              |
| seo_description | text          | Yes      | NULL           | –       | –                              |
| position        | integer       | No       | 0              | –       | –                              |
| deleted_at      | timestamp     | Yes      | NULL           | Indexed | –                              |
| timestamps      | –             | –        | –              | –       | –                              |

### 3.3 `product_attributes` (global attribute types)

| Field      | Type                           | Nullable | Default        | Indexes | Foreign Key |
| ---------- | ------------------------------ | -------- | -------------- | ------- | ----------- |
| id         | bigint                         | No       | Auto‑increment | Primary | –           |
| name       | varchar(100)                   | No       | –              | –       | –           |
| slug       | varchar(120)                   | No       | –              | Unique  | –           |
| type       | enum('select','color','radio') | No       | 'select'       | –       | –           |
| is_visible | boolean                        | No       | true           | –       | –           |
| deleted_at | timestamp                      | Yes      | NULL           | Indexed | –           |
| timestamps | –                              | –        | –              | –       | –           |

### 3.4 `attribute_options` (possible values per attribute)

| Field             | Type         | Nullable | Default        | Indexes                               | Foreign Key                            |
| ----------------- | ------------ | -------- | -------------- | ------------------------------------- | -------------------------------------- |
| id                | bigint       | No       | Auto‑increment | Primary                               | –                                      |
| attribute_id      | bigint       | No       | –              | Indexed                               | product_attributes.id (cascade delete) |
| value             | varchar(255) | No       | –              | Indexed (composite with attribute_id) | –                                      |
| swatch_hex        | char(7)      | Yes      | NULL           | –                                     | –                                      |
| position          | integer      | No       | 0              | –                                     | –                                      |
| deleted_at        | timestamp    | Yes      | NULL           | Indexed                               | –                                      |
| timestamps        | –            | –        | –              | –                                     | –                                      |
| Unique constraint | –            | –        | –              | (attribute_id, value)                 | –                                      |

### 3.5 `product_variants` (stock/SKU/price per variant)

| Field                | Type          | Nullable | Default        | Indexes | Foreign Key                  |
| -------------------- | ------------- | -------- | -------------- | ------- | ---------------------------- |
| id                   | bigint        | No       | Auto‑increment | Primary | –                            |
| product_id           | bigint        | No       | –              | Indexed | products.id (cascade delete) |
| sku                  | varchar(100)  | No       | –              | Unique  | –                            |
| price_override_usd   | decimal(10,2) | Yes      | NULL           | –       | –                            |
| price_override_ugx   | decimal(10,0) | Yes      | NULL           | –       | –                            |
| compare_at_price_usd | decimal(10,2) | Yes      | NULL           | –       | –                            |
| compare_at_price_ugx | decimal(10,0) | Yes      | NULL           | –       | –                            |
| price_currency       | char(3)       | Yes      | NULL           | –       | –                            |
| weight_grams         | integer       | Yes      | NULL           | –       | –                            |
| is_default           | boolean       | No       | false          | –       | –                            |
| position             | integer       | No       | 0              | –       | –                            |
| is_active            | boolean       | No       | true           | –       | –                            |
| deleted_at           | timestamp     | Yes      | NULL           | Indexed | –                            |
| timestamps           | –             | –        | –              | –       | –                            |

### 3.6 `product_variant_attribute_values` (pivot)

| Field               | Type   | Nullable | Default        | Indexes                                   | Foreign Key                           |
| ------------------- | ------ | -------- | -------------- | ----------------------------------------- | ------------------------------------- |
| id                  | bigint | No       | Auto‑increment | Primary                                   | –                                     |
| product_variant_id  | bigint | No       | –              | Indexed + Unique                          | product_variants.id (cascade delete)  |
| attribute_option_id | bigint | No       | –              | Indexed + Unique                          | attribute_options.id (cascade delete) |
| Unique constraint   | –      | –        | –              | (product_variant_id, attribute_option_id) | –                                     |

### 3.7 `carts`

| Field       | Type          | Nullable | Default        | Indexes | Foreign Key               |
| ----------- | ------------- | -------- | -------------- | ------- | ------------------------- |
| id          | bigint        | No       | Auto‑increment | Primary | –                         |
| user_id     | bigint        | Yes      | NULL           | Indexed | users.id (cascade delete) |
| session_id  | varchar(255)  | Yes      | NULL           | Indexed | –                         |
| guest_token | varchar(255)  | Yes      | NULL           | –       | –                         |
| total_usd   | decimal(10,2) | No       | 0              | –       | –                         |
| total_ugx   | decimal(10,0) | No       | 0              | –       | –                         |
| currency    | char(3)       | No       | 'UGX'          | –       | –                         |
| deleted_at  | timestamp     | Yes      | NULL           | Indexed | –                         |
| timestamps  | –             | –        | –              | –       | –                         |

### 3.8 `cart_items`

| Field               | Type          | Nullable | Default        | Indexes | Foreign Key                           |
| ------------------- | ------------- | -------- | -------------- | ------- | ------------------------------------- |
| id                  | bigint        | No       | Auto‑increment | Primary | –                                     |
| cart_id             | bigint        | No       | –              | Indexed | carts.id (cascade delete)             |
| product_variant_id  | bigint        | No       | –              | Indexed | product_variants.id (restrict delete) |
| quantity            | integer       | No       | 1              | –       | –                                     |
| selected_attributes | jsonb         | Yes      | NULL           | –       | –                                     |
| unit_price_usd      | decimal(10,2) | No       | –              | –       | –                                     |
| unit_price_ugx      | decimal(10,0) | No       | –              | –       | –                                     |
| line_total_usd      | decimal(10,2) | No       | –              | –       | –                                     |
| line_total_ugx      | decimal(10,0) | No       | –              | –       | –                                     |
| deleted_at          | timestamp     | Yes      | NULL           | Indexed | –                                     |
| timestamps          | –             | –        | –              | –       | –                                     |

### 3.9 `inventory_movements`

| Field              | Type                                                   | Nullable | Default        | Indexes                  | Foreign Key                          |
| ------------------ | ------------------------------------------------------ | -------- | -------------- | ------------------------ | ------------------------------------ |
| id                 | bigint                                                 | No       | Auto‑increment | Primary                  | –                                    |
| product_variant_id | bigint                                                 | No       | –              | Indexed                  | product_variants.id (cascade delete) |
| user_id            | bigint                                                 | No       | –              | Indexed                  | users.id (restrict delete)           |
| quantity_change    | integer                                                | No       | –              | –                        | –                                    |
| reason             | enum('sale','restock','adjustment','return','initial') | No       | –              | –                        | –                                    |
| reference_type     | varchar(50)                                            | Yes      | NULL           | –                        | –                                    |
| reference_id       | bigint                                                 | Yes      | NULL           | –                        | –                                    |
| note               | text                                                   | Yes      | NULL           | –                        | –                                    |
| deleted_at         | timestamp                                              | Yes      | NULL           | Indexed                  | –                                    |
| timestamps         | –                                                      | –        | –              | –                        | –                                    |
| Additional index   | –                                                      | –        | –              | created_at (for reports) | –                                    |

### 3.10 `orders`

| Field                 | Type                                                                       | Nullable | Default        | Indexes    | Foreign Key                |
| --------------------- | -------------------------------------------------------------------------- | -------- | -------------- | ---------- | -------------------------- |
| id                    | bigint                                                                     | No       | Auto‑increment | Primary    | –                          |
| user_id               | bigint                                                                     | No       | –              | Indexed    | users.id (restrict delete) |
| cashier_id            | bigint                                                                     | Yes      | NULL           | –          | users.id (null on delete)  |
| order_number          | varchar(50)                                                                | No       | –              | Unique     | –                          |
| status                | enum('pending','paid','baking','ready','collected','cancelled','refunded') | No       | 'pending'      | Indexed    | –                          |
| subtotal_usd          | decimal(10,2)                                                              | No       | –              | –          | –                          |
| subtotal_ugx          | decimal(10,0)                                                              | No       | –              | –          | –                          |
| tax_usd               | decimal(10,2)                                                              | No       | 0              | –          | –                          |
| tax_ugx               | decimal(10,0)                                                              | No       | 0              | –          | –                          |
| discount_usd          | decimal(10,2)                                                              | No       | 0              | –          | –                          |
| discount_ugx          | decimal(10,0)                                                              | No       | 0              | –          | –                          |
| shipping_usd          | decimal(10,2)                                                              | No       | 0              | –          | –                          |
| shipping_ugx          | decimal(10,0)                                                              | No       | 0              | –          | –                          |
| total_usd             | decimal(10,2)                                                              | No       | –              | –          | –                          |
| total_ugx             | decimal(10,0)                                                              | No       | –              | –          | –                          |
| currency_code         | char(3)                                                                    | No       | –              | –          | –                          |
| exchange_rate_to_base | decimal(12,4)                                                              | No       | –              | –          | –                          |
| shipping_address      | jsonb                                                                      | No       | –              | –          | –                          |
| billing_address       | jsonb                                                                      | No       | –              | –          | –                          |
| delivery_type         | enum('pickup','delivery')                                                  | No       | 'pickup'       | –          | –                          |
| delivery_notes        | text                                                                       | Yes      | NULL           | –          | –                          |
| customer_note         | text                                                                       | Yes      | NULL           | –          | –                          |
| internal_notes        | text                                                                       | Yes      | NULL           | –          | –                          |
| paid_at               | timestamp                                                                  | Yes      | NULL           | –          | –                          |
| deleted_at            | timestamp                                                                  | Yes      | NULL           | Indexed    | –                          |
| timestamps            | –                                                                          | –        | –              | –          | –                          |
| Additional index      | –                                                                          | –        | –              | created_at | –                          |

### 3.11 `order_items`

| Field                       | Type          | Nullable | Default        | Indexes | Foreign Key                           |
| --------------------------- | ------------- | -------- | -------------- | ------- | ------------------------------------- |
| id                          | bigint        | No       | Auto‑increment | Primary | –                                     |
| order_id                    | bigint        | No       | –              | Indexed | orders.id (cascade delete)            |
| product_variant_id          | bigint        | No       | –              | Indexed | product_variants.id (restrict delete) |
| product_name_snapshot       | varchar(255)  | No       | –              | –       | –                                     |
| variant_attributes_snapshot | jsonb         | Yes      | NULL           | –       | –                                     |
| quantity                    | integer       | No       | –              | –       | –                                     |
| unit_price_usd              | decimal(10,2) | No       | –              | –       | –                                     |
| unit_price_ugx              | decimal(10,0) | No       | –              | –       | –                                     |
| discount_applied_usd        | decimal(10,2) | No       | 0              | –       | –                                     |
| discount_applied_ugx        | decimal(10,0) | No       | 0              | –       | –                                     |
| line_total_usd              | decimal(10,2) | No       | –              | –       | –                                     |
| line_total_ugx              | decimal(10,0) | No       | –              | –       | –                                     |
| deleted_at                  | timestamp     | Yes      | NULL           | Indexed | –                                     |
| timestamps                  | –             | –        | –              | –       | –                                     |

### 3.12 `payments`

| Field            | Type                                          | Nullable | Default        | Indexes | Foreign Key                |
| ---------------- | --------------------------------------------- | -------- | -------------- | ------- | -------------------------- |
| id               | bigint                                        | No       | Auto‑increment | Primary | –                          |
| order_id         | bigint                                        | No       | –              | Indexed | orders.id (cascade delete) |
| transaction_id   | varchar(255)                                  | No       | –              | Unique  | –                          |
| gateway          | enum('flutterwave','pesapal')                 | No       | –              | –       | –                          |
| status           | enum('pending','success','failed','refunded') | No       | 'pending'      | Indexed | –                          |
| amount_usd       | decimal(10,2)                                 | Yes      | NULL           | –       | –                          |
| amount_ugx       | decimal(10,0)                                 | Yes      | NULL           | –       | –                          |
| currency         | char(3)                                       | No       | –              | –       | –                          |
| gateway_response | jsonb                                         | Yes      | NULL           | –       | –                          |
| paid_at          | timestamp                                     | Yes      | NULL           | –       | –                          |
| refunded_at      | timestamp                                     | Yes      | NULL           | –       | –                          |
| refund_reason    | text                                          | Yes      | NULL           | –       | –                          |
| deleted_at       | timestamp                                     | Yes      | NULL           | Indexed | –                          |
| timestamps       | –                                             | –        | –              | –       | –                          |

### 3.13 `expenses`

| Field       | Type          | Nullable | Default        | Indexes | Foreign Key                |
| ----------- | ------------- | -------- | -------------- | ------- | -------------------------- |
| id          | bigint        | No       | Auto‑increment | Primary | –                          |
| user_id     | bigint        | No       | –              | Indexed | users.id (restrict delete) |
| category    | varchar(100)  | No       | –              | Indexed | –                          |
| description | text          | Yes      | NULL           | –       | –                          |
| amount_usd  | decimal(10,2) | Yes      | NULL           | –       | –                          |
| amount_ugx  | decimal(10,0) | Yes      | NULL           | –       | –                          |
| currency    | char(3)       | No       | –              | –       | –                          |
| date        | date          | No       | –              | Indexed | –                          |
| receipt_url | varchar(500)  | Yes      | NULL           | –       | –                          |
| deleted_at  | timestamp     | Yes      | NULL           | Indexed | –                          |
| timestamps  | –             | –        | –              | –       | –                          |

### 3.14 `incomes`

| Field       | Type          | Nullable | Default        | Indexes | Foreign Key                |
| ----------- | ------------- | -------- | -------------- | ------- | -------------------------- |
| id          | bigint        | No       | Auto‑increment | Primary | –                          |
| user_id     | bigint        | No       | –              | Indexed | users.id (restrict delete) |
| source      | varchar(100)  | No       | –              | Indexed | –                          |
| description | text          | Yes      | NULL           | –       | –                          |
| amount_usd  | decimal(10,2) | Yes      | NULL           | –       | –                          |
| amount_ugx  | decimal(10,0) | Yes      | NULL           | –       | –                          |
| currency    | char(3)       | No       | –              | –       | –                          |
| date        | date          | No       | –              | Indexed | –                          |
| proof_url   | varchar(500)  | Yes      | NULL           | –       | –                          |
| deleted_at  | timestamp     | Yes      | NULL           | Indexed | –                          |
| timestamps  | –             | –        | –              | –       | –                          |

### 3.15 `customer_contacts` (CRM)

| Field             | Type          | Nullable | Default        | Indexes   | Foreign Key               |
| ----------------- | ------------- | -------- | -------------- | --------- | ------------------------- |
| id                | bigint        | No       | Auto‑increment | Primary   | –                         |
| user_id           | bigint        | No       | –              | Unique    | users.id (cascade delete) |
| phone             | varchar(50)   | Yes      | NULL           | –         | –                         |
| email             | varchar(255)  | Yes      | NULL           | –         | –                         |
| opt_in_marketing  | boolean       | No       | false          | Indexed   | –                         |
| tags              | jsonb         | Yes      | NULL           | GIN Index | –                         |
| total_spent_usd   | decimal(10,2) | No       | 0              | –         | –                         |
| total_spent_ugx   | decimal(10,0) | No       | 0              | –         | –                         |
| last_contacted_at | timestamp     | Yes      | NULL           | –         | –                         |
| deleted_at        | timestamp     | Yes      | NULL           | Indexed   | –                         |
| timestamps        | –             | –        | –              | –         | –                         |

### 3.16 `messages` (in‑app chat)

| Field        | Type      | Nullable | Default        | Indexes | Foreign Key                  |
| ------------ | --------- | -------- | -------------- | ------- | ---------------------------- |
| id           | bigint    | No       | Auto‑increment | Primary | –                            |
| sender_id    | bigint    | No       | –              | Indexed | users.id (cascade delete)    |
| recipient_id | bigint    | No       | –              | Indexed | users.id (cascade delete)    |
| order_id     | bigint    | Yes      | NULL           | Indexed | orders.id (null on delete)   |
| content      | text      | No       | –              | –       | –                            |
| is_read      | boolean   | No       | false          | Indexed | –                            |
| read_at      | timestamp | Yes      | NULL           | –       | –                            |
| parent_id    | bigint    | Yes      | NULL           | –       | messages.id (cascade delete) |
| deleted_at   | timestamp | Yes      | NULL           | Indexed | –                            |
| timestamps   | –         | –        | –              | –       | –                            |

### 3.17 `contact_submissions` (public feedback)

| Field            | Type                                                | Nullable | Default        | Indexes    | Foreign Key               |
| ---------------- | --------------------------------------------------- | -------- | -------------- | ---------- | ------------------------- |
| id               | bigint                                              | No       | Auto‑increment | Primary    | –                         |
| user_id          | bigint                                              | Yes      | NULL           | –          | users.id (null on delete) |
| name             | varchar(255)                                        | No       | –              | –          | –                         |
| email            | varchar(255)                                        | No       | –              | –          | –                         |
| phone            | varchar(50)                                         | Yes      | NULL           | –          | –                         |
| subject          | varchar(255)                                        | No       | –              | –          | –                         |
| message          | text                                                | No       | –              | –          | –                         |
| status           | enum('pending','in_progress','resolved','archived') | No       | 'pending'      | Indexed    | –                         |
| notes            | text                                                | Yes      | NULL           | –          | –                         |
| deleted_at       | timestamp                                           | Yes      | NULL           | Indexed    | –                         |
| timestamps       | –                                                   | –        | –              | –          | –                         |
| Additional index | –                                                   | –        | –              | created_at | –                         |

### 3.18 `terms` (versioned Terms of Service)

| Field        | Type         | Nullable | Default        | Indexes | Foreign Key |
| ------------ | ------------ | -------- | -------------- | ------- | ----------- |
| id           | bigint       | No       | Auto‑increment | Primary | –           |
| version      | varchar(20)  | No       | –              | –       | –           |
| title        | varchar(255) | No       | –              | –       | –           |
| content      | longText     | No       | –              | –       | –           |
| is_active    | boolean      | No       | false          | Indexed | –           |
| published_at | timestamp    | Yes      | NULL           | –       | –           |
| deleted_at   | timestamp    | Yes      | NULL           | Indexed | –           |
| timestamps   | –            | –        | –              | –       | –           |

### 3.19 `custom_quotes` (custom cake requests)

| Field              | Type                                                       | Nullable | Default        | Indexes | Foreign Key                |
| ------------------ | ---------------------------------------------------------- | -------- | -------------- | ------- | -------------------------- |
| id                 | bigint                                                     | No       | Auto‑increment | Primary | –                          |
| user_id            | bigint                                                     | Yes      | NULL           | Indexed | users.id (null on delete)  |
| email              | varchar(255)                                               | No       | –              | –       | –                          |
| phone              | varchar(50)                                                | No       | –              | –       | –                          |
| occasion           | varchar(100)                                               | Yes      | NULL           | –       | –                          |
| size               | varchar(50)                                                | No       | –              | –       | –                          |
| flavor             | varchar(100)                                               | No       | –              | –       | –                          |
| frosting           | varchar(100)                                               | Yes      | NULL           | –       | –                          |
| design_description | text                                                       | No       | –              | –       | –                          |
| image_upload       | varchar(500)                                               | Yes      | NULL           | –       | – (Spatie media)           |
| status             | enum('pending','quoted','accepted','converted','declined') | No       | 'pending'      | Indexed | –                          |
| quoted_price_usd   | decimal(10,2)                                              | Yes      | NULL           | –       | –                          |
| quoted_price_ugx   | decimal(10,0)                                              | Yes      | NULL           | –       | –                          |
| admin_notes        | text                                                       | Yes      | NULL           | –       | –                          |
| converted_order_id | bigint                                                     | Yes      | NULL           | Indexed | orders.id (null on delete) |
| deleted_at         | timestamp                                                  | Yes      | NULL           | Indexed | –                          |
| timestamps         | –                                                          | –        | –              | –       | –                          |

### 3.20 `currencies` (lookup)

| Field          | Type        | Nullable | Default        | Indexes | Foreign Key |
| -------------- | ----------- | -------- | -------------- | ------- | ----------- |
| id             | bigint      | No       | Auto‑increment | Primary | –           |
| code           | char(3)     | No       | –              | Unique  | –           |
| name           | varchar(50) | No       | –              | –       | –           |
| symbol         | varchar(10) | No       | –              | –       | –           |
| decimal_places | integer     | No       | 2              | –       | –           |
| is_base        | boolean     | No       | false          | –       | –           |
| is_active      | boolean     | No       | true           | –       | –           |
| timestamps     | –           | –        | –              | –       | –           |

### 3.21 `exchange_rates` (historical audit)

| Field              | Type          | Nullable | Default        | Indexes                                                | Foreign Key                     |
| ------------------ | ------------- | -------- | -------------- | ------------------------------------------------------ | ------------------------------- |
| id                 | bigint        | No       | Auto‑increment | Primary                                                | –                               |
| base_currency_id   | bigint        | No       | –              | Indexed                                                | currencies.id (restrict delete) |
| target_currency_id | bigint        | No       | –              | Indexed                                                | currencies.id (restrict delete) |
| rate               | decimal(12,4) | No       | –              | –                                                      | –                               |
| effective_from     | timestamp     | No       | –              | –                                                      | –                               |
| recorded_at        | timestamp     | No       | now()          | –                                                      | –                               |
| timestamps         | –             | –        | –              | –                                                      | –                               |
| Unique constraint  | –             | –        | –              | (base_currency_id, target_currency_id, effective_from) | –                               |

### 3.22 `shop_settings` (admin config)

| Field      | Type                                      | Nullable | Default        | Indexes | Foreign Key |
| ---------- | ----------------------------------------- | -------- | -------------- | ------- | ----------- |
| id         | bigint                                    | No       | Auto‑increment | Primary | –           |
| key        | varchar(100)                              | No       | –              | Unique  | –           |
| value      | text                                      | Yes      | NULL           | –       | –           |
| type       | enum('string','integer','boolean','json') | No       | 'string'       | –       | –           |
| group      | varchar(50)                               | No       | 'general'      | Indexed | –           |
| is_public  | boolean                                   | No       | false          | –       | –           |
| timestamps | –                                         | –        | –              | –       | –           |

---

## 4. Notes on Implementation

- **Soft Deletes**: Every table includes `deleted_at` with an index. This powers the Trash/Recycle Bin feature.
- **PostgreSQL 17**:
    - Use `jsonb` for flexible/semi‑structured data (e.g., selected_attributes, shipping_address, tags).
    - For tags on `customer_contacts`, consider a GIN index for fast `@>` (contains) queries.
- **Foreign Key Actions**:
    - `cascadeOnDelete` – used for dependent children (order_items, cart_items, payments).
    - `restrictOnDelete` – prevents deleting parents with active children (e.g., product with order history).
    - `nullOnDelete` – used where preserving history matters (e.g., category removed but product remains).
- **Currency fields**: USD stored as `decimal(10,2)` (cents). UGX stored as `decimal(10,0)` (no decimals) as per local financial practice.
- **Exchange Rate**: The `exchange_rate_to_base` in orders locks the rate at purchase time; the base currency is defined in `currencies` where `is_base = true`.

---

**Last reviewed**: 2026-06-25
**Status**: Ready for migration generation.
