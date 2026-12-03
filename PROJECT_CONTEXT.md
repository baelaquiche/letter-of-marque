# Project Context & Architecture Blueprint

## 1. Purpose & Learning Goal
- **Goal:** Build a production-like, distributed microservice sandbox from scratch to master DevOps, backend architecture, and AppSec/DevSecOps concepts.
- **Role & Mindset:** Treat this as a real, hardened production system (not a toy demo), while keeping boilerplate minimal so development stays fast (1–2 hours/week pace).
- **Security Focus:** Every feature or infrastructure layer must support intentional fault-injection (`FAULT_*` env flags) to practice OWASP API Top 10, network isolation, and automated security/E2E testing.

## 2. Host Environment & Tooling
- **OS:** CachyOS (Arch Linux)
- **Local Runtime:** Docker, Docker Compose, OpenJDK 21, Maven, Node.js/npm, curl, jq
- **Version Control & CI/CD:** GitHub (public repository), GitHub Actions, GitHub Container Registry (`ghcr.io`), and GitHub Webhooks (with `X-Hub-Signature-256` verification).

## 3. Target Architecture (Production-Like Layers)
1. **Edge / Reverse Proxy (`nginx`):**
   - Only entry point exposed to the host (`8080:80`).
   - Enforces rate limiting, forwards `X-Request-Id` for distributed tracing, and hides internal services.
2. **Core Backend (`core-service` - Java 21 / Spring Boot):**
   - Isolated on an internal Docker network (not directly exposed to the host).
   - Exposes REST endpoints (`/api/health`, `/api/bookings/{id}`, etc.) and controlled vulnerability toggles via environment variables (e.g., `FAULT_IDOR_BOOKING=true|false`).
3. **Data & Async Layer (Planned Expansion):**
   - **PostgreSQL:** Internal network only, persistent state.
   - **Kafka + Schema Registry + WireMock:** Event-driven communication and third-party downstream stubbing.
4. **Observability:**
   - Structured JSON logging with correlation IDs (`X-Request-Id`), later shipping to Kibana/ELK.
5. **Orchestration (Final Phase):**
   - Translate Docker Compose services into minimal Kubernetes manifests (`Deployment`, `Service`, `Ingress`, `NetworkPolicy`, `Secrets`).

## 4. Repository Structure
```text
/
├── docker-compose.yml       # Local orchestration with public & internal networks
├── .env                     # Local fault flags (gitignored)
├── edge/
│   └── nginx.conf           # Rate limiting, headers, routing
├── core-service/            # Spring Boot microservice (Dockerfile + Maven)
├── security-tests/          # Bash/curl & Playwright API security/smoke tests
└── .github/workflows/       # CI pipelines (build, test, Docker push)
```