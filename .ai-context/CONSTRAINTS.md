# Engineering Constraints & Anti-Patterns

- **No Over-Engineering:** Use Java 21 `record` types for DTOs instead of Lombok or MapStruct; keep controller → service → repository layers simple and readable.
- **No Unapproved Changes:** Never alter existing endpoints, database schemas, or `.ai-context/` docs without explicit user approval (`ok`).
- **Sync Docs on Approval:** Once a change is approved, update `ADR.md`, `DATA_AND_API.md`, or `ARCHITECTURE.md` in the same step.
- **Network Isolation:** Only `edge-proxy` binds to host ports; databases, brokers, and microservices stay strictly on `internal-net`.