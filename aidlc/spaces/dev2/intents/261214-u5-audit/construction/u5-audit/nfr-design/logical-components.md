# Logical Components — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`)
> **Upstream**: tech-stack-decisions.md, performance-requirements.md, security-requirements.md, scalability-requirements.md, reliability-requirements.md, observability-requirements.md, functional-spec.md, contract-summary.md (Contracts 4/6/7)
> **Confirmed answers**: nfr-design-questions.md Q1–Q6 (A, A, A, A, B, A)

```yaml
components:
  - name: AuditComponent
    kind: module (monolith-shared, TypeScript)
    owns: AuditLog entity, AuditServiceV1 interface (Contract 4), GET /audit route
    connects:
      - to: BookingUnit (U4) — consumed from, via AuditServiceV1.logEvent, same transaction
      - to: AuthUnit (U1) — consumes AuthServiceV1.validateToken (Contract 6)
    state: none in-process; all state in PostgreSQL
  - name: AuditRepository
    kind: data access (parameterized queries only)
    owns: INSERT and SELECT statements for audit_log; pagination and filter logic
  - name: audit_log (table)
    kind: PostgreSQL table + audit-scoped DB role (schema owner)
    owns: immutable rows (INSERT/SELECT-only app role)
  - name: idx_audit_timestamp (index)
    kind: PostgreSQL index on (timestamp DESC)
    owns: newest-first ordering for GET /audit
```

## Service Boundaries

One deployable, no service boundary inside the unit — the audit unit is a module of the shared
monolith (Q4=A of tech stack):

- **External surface**: `GET /audit` only. The route handler is the unit's single HTTP
  component: token validation → admin role check → parameter validation → repository query →
  AuditLogEntry mapping (Contract 7 shape).
- **Internal surface**: `AuditServiceV1.logEvent` (Contract 4) — a function boundary, not a
  service boundary. BookingUnit calls it inside its own transaction; the boundary carries no
  network protocol, no serialization, and no timeout beyond the caller's transaction.

## Failure Domains & Blast Radius

| Failure domain | Blast radius | Isolation strategy |
|----------------|--------------|--------------------|
| `logEvent` insert failure | Rolls back the one booking transaction it belongs to; other bookings unaffected (each transaction has its own connection) | per-transaction connection use; no shared mutable state |
| `GET /audit` failure | Admin queries fail; booking flows unaffected (read path is disjoint from the write path) | read-only repository path; no locks shared with writers beyond MVCC |
| Database unavailability | Booking operations fail closed (write path), admin queries fail (read path) | no backlog to drain; recovery is transparent when the database returns |
| Application role privilege escalation | Bounded by INSERT/SELECT-only grant — history cannot be rewritten | privilege model is the isolation mechanism (BR1.4) |

## Component Isolation Strategy

- **Write path isolation from everything**: the insert runs only on the caller's transaction
  connection; the module allocates no resources and holds no state, so no cross-booking or
  cross-request interference is possible.
- **Read path isolation from the write path**: `GET /audit` is a separate route and a separate
  repository method; filters and pagination live only there. A read-path defect cannot touch a
  committed row.
- **Failure blast radius of the unit as a whole**: the audit write failure is a booking failure
  by design (fail-closed, NFR3.5) — the blast radius is "the booking in progress", never
  "the monolith".
- **Shared resource identification**: the only shared resources are (a) the monolith's
  connection pool and (b) the PostgreSQL database — both shared monolith-wide, owned by
  Infrastructure Design; the unit adds none of its own.

## Where NFR Patterns Apply

| Component | NFR patterns applied |
|-----------|----------------------|
| Route handler (GET /audit) | authn/authz checks, parameter validation, p95 timing instrument |
| AuditServiceV1.logEvent | one-statement same-transaction insert, fail-fast throw, write-outcome log line |
| AuditRepository | parameterized queries, `(timestamp DESC)` index usage, offset pagination |
| audit_log + role | privilege-enforced immutability, growth/partitioning trigger surface |

## Traceability

- Contract 4/6/7 boundaries → AuditComponent surfaces above.
- tech-stack-decisions.md → monolith-shared module, audit-scoped role.
- performance-design.md / scalability-design.md / reliability-design.md / security-design.md /
  observability-design.md → the per-component patterns in the tables above.