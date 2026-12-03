# System Architecture & Engineering Blueprint

## 1. Purpose & Mindset
- **Goal:** Build a production-like, distributed e-commerce backend and web storefront (`shop.local`, `api.local`, `admin.local`) to master DevOps, microservice architecture, and AppSec/DevSecOps concepts.
- **Language Policy:** All code, comments, commit messages, logs, API documentation, and repository docs must be strictly in **English**. (The application itself supports `en` and `hu` localization for end-users).
- **Hardware & Storage Strategy (CachyOS Linux, 32 GB RAM):**
  - Keep the repository, persistent Docker volumes (PostgreSQL data, Kafka logs), and Docker data-root on the **2 TB HDD** (e.g., `/mnt/hdd/projects/<repo-name>` and `/mnt/hdd/docker-volumes/`) to preserve space on the 500 GB SSD.
  - Leverage the 32 GB RAM to comfortably run multiple JVM microservices, Kafka, PostgreSQL, and WireMock simultaneously.

---

## 2. Target Microservice Architecture
The system is split into distinct, single-responsibility services communicating over an isolated internal Docker network (`internal-net`), with only `nginx` exposed on `public-net`:

1. **`edge-proxy` (`Nginx`):**
   - Single public entry point (`8080:80`).
   - Routes subdomain traffic (`shop.local`, `api.local`, `admin.local`), applies rate limiting, sets security headers, and injects `X-Request-Id` for distributed tracing.
2. **`storefront-web` (Minimal Responsive Frontend):**
   - Lightweight, responsive web UI (desktop + mobile viewport) served under `shop.local` and `admin.local`.
   - Consumes `api.local` via REST/JSON (prepared for browser-level security testing such as XSS, CSRF, and CORS misconfigurations).
3. **`catalog-service` (Java 21 / Spring Boot):**
   - Manages products, categories, localization (`en`/`hu`), keyword search, filtering, and stock counts.
   - Connects to its own PostgreSQL schema/database.
4. **`order-service` (Java 21 / Spring Boot):**
   - Manages shopping carts, promo codes/coupons, checkout, order state machine (`PENDING_PAYMENT` → `PAID` / `FAILED` → `SHIPPED`), and customer order history.
   - Receives payment provider callbacks (`/api/webhooks/payment`) and publishes order events to Kafka.
5. **`notification-worker` (Java 21 / Spring Boot):**
   - Kafka consumer listening for `order.paid` / `order.confirmed` events.
   - Generates and logs localized email confirmations/invoices (no synchronous HTTP exposure).
6. **Infrastructure & Stubs (Internal Network Only):**
   - **`postgres`:** Persistent relational storage for `catalog-service` and `order-service`.
   - **`kafka` (KRaft mode, no Zookeeper):** Event bus for asynchronous order notifications.
   - **`payment-mock` (`WireMock`):** Simulates an external payment gateway and triggers asynchronous payment webhooks back to `order-service`.

---

## 3. Security & Fault-Injection Design (`FAULT_*` Flags)
Every microservice must support environment-driven vulnerability toggles (`false` = hardened/secure by default, `true` = intentionally vulnerable) so automated security tests can verify both exploitability and remediation later:

- `FAULT_IDOR_ORDERS` (`order-service`): Skip ownership validation on `GET /api/orders/{id}`.
- `FAULT_TRUST_CLIENT_PRICE` (`order-service`): Accept client-sent unit prices or negative item quantities during checkout.
- `FAULT_COUPON_NO_LOCK` (`order-service`): Disable pessimistic/optimistic locking on single-use promo codes (race condition target).
- `FAULT_WEBHOOK_UNSIGNED` (`order-service`): Bypass HMAC-SHA256 signature verification on `POST /api/webhooks/payment`.
- `FAULT_SQLI_SEARCH` (`catalog-service`): Use raw string concatenation instead of parameterized queries in product search.
- `FAULT_CORS_PERMISSIVE` / `FAULT_REFLECTED_XSS` (`edge-proxy` / `storefront-web`): Allow wildcard origins with credentials or unescaped rendering for browser-side security testing.

---

## 4. Testing Strategy (Preparation for Future Automation)
- **Current Phase:** Do **not** generate automated test suites yet. Focus on clean, runnable services and endpoints.
- **Design for Testability:**
  - Expose deterministic REST endpoints, predictable HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`), and `/actuator/health` or `/api/health` checks on every service.
  - Keep frontend DOM elements clean with stable `data-testid` attributes so browser-based security tests (XSS, CSRF, auth bypass) can be added cleanly later without full UI regression suites.

---

## 5. Repository Layout
```text
/
├── ARCHITECTURE.md          # Technical blueprint (this file)
├── PRODUCT.md               # Functional & business requirements
├── docker-compose.yml       # Full microservice orchestration + HDD volume mounts
├── .env.example             # Default FAULT_* flags and HDD path configuration
├── edge/
│   └── nginx.conf           # Subdomain routing, rate limits, X-Request-Id, CORS
├── storefront-web/          # Responsive HTML/JS/CSS frontend (desktop & mobile)
├── catalog-service/         # Spring Boot microservice (products, search, stock)
├── order-service/           # Spring Boot microservice (cart, checkout, webhooks)
├── notification-worker/     # Spring Boot Kafka consumer (async notifications)
├── wiremock/                # Payment gateway stub mappings
├── security-tests/          # Reserved for future API & browser security suites
└── .github/workflows/       # Reserved for CI/CD pipelines