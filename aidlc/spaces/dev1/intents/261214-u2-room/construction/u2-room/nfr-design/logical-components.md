# Logical Components — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Consumes**: `nfr-requirements/tech-stack-decisions.md` (D-1), `nfr-requirements/*.md` (all five NFR requirement files), `functional-design/functional-spec.md` (WF2.1–WF2.6), `inception/contract-design/contract-summary.md` (Contracts 2, 5), `nfr-design-questions.md` (Q1–Q3)
> **Purpose**: component-level inventory of where this unit's NFR patterns apply — the bridge between the NFR design decisions and Infrastructure Design.

---

## Component inventory

u2-room is a module inside the single `apps/api` monolith deployable (D-1). Its logical components:

| Component | Responsibility | NFR patterns applied here |
|-----------|----------------|---------------------------|
| Room HTTP handlers | The five room endpoints (WF2.1–WF2.5): routing, auth mapping (401/403), boundary validation (BR2.7), ProblemDetails responses | Security (auth/role checks, input validation), Observability (route labels for shared metrics middleware, deactivation-conflict counter), Reliability (auth failure → 401/403) |
| RoomServiceV1 | In-process consumer interface (WF2.6): `getRooms()`, `getBookings()` — direct queries on shared tables | Performance (NFR1.4.4 in-process budget), Reliability (NFR3.3.2 honest reads) |
| Room repository | Parameterized queries against `rooms` (+ reads on shared `bookings` for BR2.4 and `getBookings`) | Security (NFR2.11.1), Scalability (NFR1.5.4 shared index) |
| Room write transaction | Validation + BR2.3 uniqueness + BR2.4 blocking check in one transaction | Reliability (NFR3.3), Concurrency (NFR1.5.5) |

## Service boundaries and shared resources

- **Boundary to consumers**: `RoomServiceV1` (Contract 2, in-process, owned by RoomUnit, interface versions in code). BookingUnit (u4-booking) consumes it for availability enrichment and overlap checks.
- **Boundary to auth**: `AuthServiceV1.validateToken` (Contract 5, in-process, owned by AuthUnit). Called as a plain synchronous call; failures throw and map to 401/403 (Q2 decision).
- **Shared resources this unit touches**: the shared `rooms` table (owns its rows), the shared `bookings` table (reads only — BR2.4 precondition and `getBookings`), the shared database pool, the shared metrics middleware, the shared structured logger, and the shared monolith dashboard.

## Failure domains and blast radius

| Failure | Blast radius | Containment |
|---------|--------------|-------------|
| Database outage | All room endpoints fail (5xx); deactivation fails closed (NFR3.5.1) | Shared monolith recovery; no room-local state to lose |
| Token validation failure | Single request → 401; no cascading failure | Fail fast per request (NFR3.3.1) |
| BR2.4 precondition read failure | That deactivation attempt fails (5xx); no silent deactivation | Fail closed (NFR3.5.1) |
| Duplicate-name write race | One request gets 409; no lock contention | Partial unique index resolves at the DB (NFR1.5.5) |
| Room module defect | Room endpoints and `RoomServiceV1` consumers (BookingUnit reads) | Module isolation inside the monolith; booking writes do not depend on room writes |

## Component isolation strategy

No process-level isolation applies at pilot scale — everything shares the monolith's process, pool, and deployment. Isolation is **module-level**: u2-room owns its table rows and its interface; it never writes another unit's tables (bookings are read-only here), and its dependencies (auth, database) are injected from the monolith's shared wiring, so u2-room introduces no new deployable, no new failure domain, and no new infrastructure component.
