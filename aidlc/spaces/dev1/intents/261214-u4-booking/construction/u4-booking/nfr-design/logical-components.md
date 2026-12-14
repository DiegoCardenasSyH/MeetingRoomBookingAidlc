# Logical Components — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Purpose**: logical inventory of where the NFR design decisions live inside this unit — the bridge between the NFR design documents and infrastructure design. Service boundaries, failure domains, blast radius, isolation, and shared resources.
> **Upstream**: performance-design.md, security-design.md, reliability-design.md, scalability-design.md, observability-design.md, performance-requirements.md, security-requirements.md, scalability-requirements.md, reliability-requirements.md, observability-requirements.md, tech-stack-decisions.md, functional-spec.md, contract-summary.md

## Component Inventory

All components are logical modules of the single `apps/api` deployable (Express 5, `pg`, TypeScript — tech-stack-decisions.md). There are no separate processes; isolation below is in-process.

| Component | Responsibility | NFR decisions it owns |
|---|---|---|
| **Auth middleware** | Runs `AuthServiceV1.validateToken` on every request (no JWT parsing here); attaches `userId`/`role`; fail-closed on timeout/error | Q1; NFR2.1, NFR2.1.a, REL-u4.5 |
| **Authorization guards** | Owner/admin checks per endpoint from token identity only | NFR2.2, NFR2.2.a |
| **Request validation layer** | Boundary validation of roomId, ranges, idempotency key, pagination, config inputs | SEC-u4.3, SEC-u4.4, SC-u4.2 |
| **ConfigComponent + TTL cache** | Business hours, holidays, rate-limit values; 60 s TTL, invalidated on admin write | Q4; NFR1.1 |
| **Availability orchestrator** | Parallel bounded fan-out (10) over `RoomServiceV1.getBookings`, 2 s aggregate deadline, no partial answers | Q3; NFR1.1, REL-u4.3 |
| **Booking service (create/cancel)** | Idempotency check, kernel overlap check, one DB transaction spanning booking insert + audit call | NFR1.2, NFR2.4, REL-u4.4, BR1.5 |
| **Persistence layer** | `pg` pool (max 10, 5 s acquire timeout), parameterized SQL, exclusion-constraint insert | Q5; NFR2.6, NFR3.2 |
| **Timeout envelopes** | Race each logical collaborator call against its budget (auth 5 s, RoomUnit 2 s) | REL-u4.3, Contract 1/2 |
| **Error mapper** | RFC 7807 Problem Details for every failure; no internals leaked | NFR2.5 |
| **Metrics registry + `/metrics`** | Prometheus text exposition of the three counters + uptime gauge | Q6; OBS-u4.3 |
| **Health endpoint** | `/health`: liveness + DB deep check | REL-u4.2, OBS-u4.2 |
| **Structured logger** | One JSON line per request outcome; domain event lines correlated to audit | OBS-u4.1 |

## Service Boundary

- One deployable service (`apps/api`) exposing the Contract 7 public endpoints. Collaborators (AuthUnit, RoomUnit, AuditUnit) are in-process TypeScript interfaces; `SchedulingKernelV1` is a build-time import from `packages/scheduling`. The unit's boundary with them is the contract surface, not a network edge — so this unit's failure domain contains no network hops.

## Failure Domains and Blast Radius

| Failure domain | Blast radius | Recovery |
|---|---|---|
| RoomUnit unavailable/slow | Availability and booking-create requests fail 503-class within 2 s; reads list/config unaffected (config is cached) | Surface 503; client retries (idempotency-safe on create) |
| AuthServiceV1 failure | All endpoints refuse closed (401/503) — total by design | Surface; nothing partially served |
| AuditUnit write failure | The one booking operation rolls back; no partial state | Transaction rollback is the recovery |
| DB pool exhaustion | Requests fail 503 after 5 s acquire timeout | Pressure clears as short transactions finish; pool sizing is the review trigger |
| Process crash | No data loss (all durable state in PostgreSQL); TTL cache repopulates | Restart automation via `/health` |
| Config misconfiguration | Fatal at startup — the unit refuses to serve | Fix config, restart |

## Isolation Strategy

- **In-process bulkheads by budget, not by thread pool**: each collaborator call sits inside its own timeout envelope, so a slow RoomUnit read cannot hang the auth path or a config read. The single-threaded Node event loop is protected by keeping every blocking operation off it (async `pg` I/O; pure kernel functions are fast and bounded).
- **Write-path isolation from read-path staleness**: the TTL cache serves only config; it can never supply stale room/booking state to a write decision.

## Shared Resources

| Resource | Shared with | Coordination |
|---|---|---|
| PostgreSQL instance | All units (Auth, Room, Audit) | Connection pool max 10 (Q5) keeps this unit's share bounded; exclusion constraint and indexes are schema-level agreements |
| Rate-limit configuration | Gateway/auth middleware (consumer), admins (writers) | This unit stores and serves; enforcement is at the gateway (Q2, BR4.4) |
| Audit trail (AuditLog table) | AuditUnit owns reads and writes | This unit writes via Contract 4 in the same transaction; never reads audit rows |
| `/metrics` scrape target | Staging dashboard | Per-instance exposition; aggregated by the dashboard |

## Bridge to Infrastructure Design

The infrastructure stage owns: process/container topology for the stateless service, PostgreSQL backup/restore and sizing for the shared instance, gateway deployment (rate-limit enforcement + security headers), secrets delivery (DB credentials, JWT verification material), and the staging dashboard that scrapes `/metrics` and probes `/health`. Nothing in this unit's design requires infrastructure beyond one stateless process and the shared DB.
