# Product Specification & Functional Requirements

## 1. Product Vision
A modern, production-like **E-Commerce Webshop** built to simulate real-world business workflows, distributed backend communication, and security vulnerabilities. The platform serves web browsers (desktop and responsive mobile view) via a public storefront and an administrative interface, backed by a RESTful API architecture.

*Note: There is no native mobile app, but the backend API is designed as a headless JSON API capable of serving mobile clients (token-based auth, stateless requests).*

---

## 2. Domain Routing & Multi-Language Support
- **Subdomains (simulated locally via `/etc/hosts` or reverse proxy routing):**
  - `shop.local` — Public customer-facing web storefront (responsive desktop + mobile view).
  - `api.local` — Core backend REST API gateway.
  - `admin.local` — Internal back-office portal for inventory and order management.
- **Localization (i18n):**
  - Supports **Hungarian (`hu`)** and **English (`en`)** via URL path/header (`Accept-Language`) for product descriptions, UI labels, and email notifications.

---

## 3. Core Functional Modules

### 3.1. Product Catalog, Search & Filtering
- **Product Browsing:** Display products with ID, localized name/description, category, price, and real-time stock count.
- **Search & Filter:**
  - Keyword search by product name or description.
  - Filtering by category, price range (`minPrice`, `maxPrice`), and availability (`inStockOnly`).
  - Sorting by price or name.
- **Inventory Control:** Products with `0` stock cannot be ordered; stock is decremented atomically upon order placement and released if payment fails.

### 3.2. Cart, Promotions & Checkout
- **Cart Management:** Users can add/remove items and adjust quantities.
- **Promo Codes / Coupons:** Optional single-use discount codes applied during checkout (percentage or fixed amount).
- **Order Creation:** Submitting checkout creates an order in `PENDING_PAYMENT` status with a snapshot of item prices at purchase time.

### 3.3. Payment Processing
- **Payment Methods:**
  - **Online Card Payment:** Handled via an external simulated payment provider (WireMock) that triggers an asynchronous callback (`/api/webhooks/payment`).
  - **Cash on Delivery (COD):** Moves order directly to `CONFIRMED` without external payment callback.
- **Order State Machine:**
  - `PENDING_PAYMENT` → `PAID` (on valid payment webhook) → `SHIPPED`
  - `PENDING_PAYMENT` → `FAILED` (on payment decline/timeout; triggers stock release)

### 3.4. Customer Accounts & Asynchronous Notifications
- **Order History:** Authenticated customers can view only their own orders and current statuses.
- **Async Notifications:** When an order reaches `PAID` or `CONFIRMED`, an event is published to a message queue, and a background worker sends/logs a localized order confirmation & invoice summary.

---

## 4. Security & Fault-Injection Scenarios (AppSec / QA Targets)
Every major business flow must support toggleable vulnerabilities via `FAULT_*` environment flags for hands-on security testing:
1. **IDOR / BOLA (`FAULT_IDOR_ORDERS`):** Access another user's order details or invoice by manipulating the order ID.
2. **Payment Webhook Spoofing (`FAULT_WEBHOOK_UNSIGNED`):** Bypass HMAC signature verification on `/api/webhooks/payment` to mark unpaid orders as `PAID`.
3. **Business Logic / Price & Quantity Tampering (`FAULT_TRUST_CLIENT_PRICE`):** Allow negative quantities in cart or client-supplied item prices at checkout.
4. **Coupon Race Condition (`FAULT_COUPON_NO_LOCK`):** Allow a single-use promo code to be redeemed multiple times concurrently.
5. **SQL Injection in Search (`FAULT_SQLI_SEARCH`):** Unsafe string concatenation in product keyword search/filtering.

---

## 5. Phased Delivery Plan
- **Phase 1 (MVP):** `api.local` + `shop.local` (minimal responsive web UI), Product Catalog + Search/Filter, Order creation, `FAULT_IDOR_ORDERS` & `FAULT_TRUST_CLIENT_PRICE`.
- **Phase 2:** PostgreSQL persistence, localized (`hu`/`en`) catalog & responses, Coupon logic + race condition toggle.
- **Phase 3:** Simulated Payment Provider (WireMock) + Payment Webhook (`FAULT_WEBHOOK_UNSIGNED`) + Async Queue worker for email confirmations.
- **Phase 4:** `admin.local` back-office route, full OWASP API automated test suite (Playwright/curl), and Kubernetes deployment manifests.