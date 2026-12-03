# Architecture Decision Records (ADR)

## ADR-0001: Multi-Service Backend Over Monolith
- **Status:** Accepted
- **Context:** Build a realistic distributed backend (`catalog-service`, `order-service`, `notification-worker`) behind an edge proxy on CachyOS.
- **Decision:** Split core business domains into separate Spring Boot services with explicit contracts and async events.

## ADR-0002: Storage on 2 TB HDD
- **Status:** Accepted
- **Context:** 500 GB SSD + 2 TB HDD available; disk capacity matters more than raw disk speed here.
- **Decision:** Keep project files and persistent Docker data under `/home/baelaquiche/HDDstorage/`.

## ADR-0003: Headless API Without Native Mobile App
- **Status:** Accepted
- **Context:** Web storefront (`shop.local`), admin (`admin.local`), and API (`api.local`) are needed without mobile build overhead.
- **Decision:** Build a responsive web UI and a JSON REST API compatible with mobile-style clients.