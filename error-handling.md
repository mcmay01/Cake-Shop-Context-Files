# Error Handling – Cake Shop Management System

> **Purpose**: This document defines standardised error responses, HTTP status codes, logging practices, and user‑facing message formats. It ensures consistency across all endpoints and prevents the AI from exposing internal system details or using inconsistent error structures.

---

## 1. Standard Error Response Structure

All JSON error responses (for API, AJAX, and Inertia validation failures) must follow this structure:

```json
{
  "success": false,
  "message": "Human-readable error description",
  "code": "ERROR_CODE_STRING",
  "data": null,
  "errors": {}
}
```

- `message`: User‑friendly, non‑technical, localised in English.
- `code`: A short, uppercase string for internal or client‑side routing (e.g., `VALIDATION_ERROR`, `PERMISSION_DENIED`, `RESOURCE_NOT_FOUND`, `WEBHOOK_SIGNATURE_FAILED`).
- `data`: Optional additional data (e.g., the affected entity ID) – use sparingly.
- `errors`: Only present for 422 validation errors. Contains field‑specific messages.

---

## 2. HTTP Status Code Mapping

| Status Code | Use Case | Example Scenario |
|-------------|----------|------------------|
| 200 | Success (GET, POST, PUT, PATCH, DELETE) | Order created successfully; cart updated. |
| 201 | Resource created | POST to `/admin/products` returns 201. |
| 400 | Bad request (malformed payload) | Missing required field in webhook payload (not validation). |
| 401 | Unauthenticated | Accessing protected route without valid session/token. |
| 403 | Permission denied (Spatie gate) | Cashier tries to delete a product. |
| 404 | Resource not found | GET `/admin/products/9999` where product does not exist. |
| 422 | Validation failure (Laravel Form Request) | Product name empty; email not unique. |
| 429 | Too many requests | Rate limiting exceeded (checkout, login, cart sync). |
| 500 | Internal server error | Unexpected exception (database down, missing env var). Always log these. |

---

## 3. Validation Error Format (Laravel Form Requests)

When using Laravel Form Requests (e.g., `ProductRequest`), the default validation exception will be caught and transformed to the standard format using `Illuminate\Validation\ValidationException`.

**Ensure**: In `App\Exceptions\Handler`, the `render()` method should check if the request expects JSON and return the structured error.

---

## 4. Logging Levels & Channels

| Level | When to Use | Example |
|-------|-------------|---------|
| emergency | System completely unusable. | Database connection lost; Redis fails. |
| alert | Immediate action required. | Payment webhook signature verification fails consistently; likely an attack. |
| critical | Critical system failure. | Job fails after retries (e.g., `DeductInventoryJob`). |
| error | Runtime errors that do not stop the system. | Exception during media processing; 500 response. |
| warning | Unexpected but recoverable situations. | Duplicate webhook received; low‑stock alert triggered. |
| notice | Normal but significant events. | Order status changed; user registered. |
| info | Informational events. | Webhook received; job dispatched; report generated. |
| debug | Detailed debugging information. | Only enabled in `APP_DEBUG=true` – never in production. |

**Channel**: Use `stack` (which writes to daily and slack if configured). For webhooks, write a separate log file `webhooks.log` to isolate payment traffic.

---

## 5. User‑Facing Error Messages (English)

These are hard‑coded fallbacks – they must never reveal stack traces or internal identifiers.

| Scenario | Message |
|----------|---------|
| Permission denied | "You do not have permission to perform this action." |
| Resource not found | "The resource you are looking for does not exist." |
| Validation error | "Please correct the errors below." (The field‑specific messages are provided in the `errors` object). |
| General server error | "Something went wrong. Our team has been notified." (for 500 errors). |
| Rate limited | "Too many requests. Please wait a moment and try again." |
| Webhook signature invalid | "Webhook signature verification failed." (logged with alert level). |
| Duplicate transaction | "Transaction already processed." (return 200 OK to gateway, but log as warning). |
| Insufficient stock | "Not enough stock available for {product name}." |
| Invalid status transition | "Order status cannot be changed from {from} to {to}." |

---

## 6. Exception Handling – AI Instructions

When generating exception handling logic, the AI must:

1. Catch specific exceptions (e.g., `ModelNotFoundException`, `ValidationException`, `AuthorizationException`) and return the appropriate HTTP status and structured error.
2. Never expose stack traces in production – set `APP_DEBUG=false` in production `.env`.
3. Log all 500 errors with full context (request URL, user ID, payload) for debugging.
4. For webhooks, log the raw request payload before and after validation to assist with troubleshooting.

**Example Logic (Plain English)**:
- In `App\Exceptions\Handler`, override `render()`.
- If request expects JSON, return JSON error structure.
- If exception is `ValidationException`, return 422 with field errors.
- If exception is `AuthorizationException`, return 403.
- If exception is `ModelNotFoundException`, return 404.
- Otherwise, log the error (with `error` level) and return 500 with the generic message.

---

## 7. Webhook‑Specific Error Handling

| Error | HTTP Response | Log Level | Action |
|-------|---------------|-----------|--------|
| Signature mismatch | 403 Forbidden (or 400) | alert | Log IP and payload; alert admin manually. |
| Malformed payload (missing fields) | 422 Unprocessable Entity | warning | Log raw payload; do not retry (gateway receives 422). |
| Duplicate transaction | 200 OK (idempotent) | info | Ignore duplicate; do not process again. |
| Database error during processing | 500 Internal Server Error | critical | Log error; gateway will retry (we must handle idempotency to avoid double processing on retry). |

**Important**: Always return `200 OK` for duplicate webhooks, even if the payload is malformed (but log the malformed payload). This prevents the gateway from retrying indefinitely.

---

## 8. Inertia Error Handling (Server‑Side)

- Inertia automatically handles 403 and 404 errors via the `HandleInertiaRequests` middleware.
- For validation errors, Inertia automatically injects errors into the props – you must not override that; it will display field‑specific error messages on the frontend.
- For all other errors, ensure the `HandleInertiaRequests` middleware returns an Inertia response with status set appropriately.

**AI Rule**: When writing controllers, do not manually render `view()` for errors. Let Laravel's exception handler do the work.

---

## 9. Custom Error Codes (String Constants)

Use these codes in the `code` field of the error response:

| Code | Description |
|------|-------------|
| `VALIDATION_ERROR` | Form validation failed. |
| `PERMISSION_DENIED` | User does not have the required permission/role. |
| `RESOURCE_NOT_FOUND` | The requested resource does not exist. |
| `WEBHOOK_SIGNATURE_FAILED` | HMAC signature verification failed. |
| `DUPLICATE_TRANSACTION` | Transaction ID already processed (idempotent). |
| `INSUFFICIENT_STOCK` | Variant stock insufficient for order. |
| `INVALID_STATUS_TRANSITION` | Order status change not allowed. |
| `RATE_LIMIT_EXCEEDED` | Rate limit hit. |
| `SYSTEM_ERROR` | Catch‑all for 500 errors. |

---

## 10. Example Error Response (Validation)

```json
{
  "success": false,
  "message": "Please correct the errors below.",
  "code": "VALIDATION_ERROR",
  "data": null,
  "errors": {
    "name": ["The product name is required."],
    "base_price_usd": ["The price must be a valid number."]
  }
}
```

---

## 11. Example Error Response (Permission Denied)

```json
{
  "success": false,
  "message": "You do not have permission to perform this action.",
  "code": "PERMISSION_DENIED",
  "data": null,
  "errors": {}
}
```

---

**Last reviewed**: 2026-06-25
**Status**: Ready for implementation.
