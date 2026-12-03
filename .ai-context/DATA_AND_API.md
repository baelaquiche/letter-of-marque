# Initial Data & API Sketch (Draft)

## Core Entities
- **Product:** `id`, `sku`, `nameEn`, `nameHu`, `price`, `stock`
- **Order:** `id`, `userId`, `status` (`PENDING_PAYMENT`, `PAID`, `FAILED`, `SHIPPED`), `items`, `totalAmount`

## Initial Endpoints (Subject to Change After Approval)
- `GET /api/products` — list/filter/search products
- `POST /api/orders` — create order from cart items
- `GET /api/orders/{id}` — fetch order details