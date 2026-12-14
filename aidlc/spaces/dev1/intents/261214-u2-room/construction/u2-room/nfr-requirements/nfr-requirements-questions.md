# NFR Requirements Questions — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Upstream NFRs**: NFR1 (Performance), NFR2 (Security), NFR3 (Reliability), NFR4 (Data Retention)
> **Context**: requirements.md sets pilot-scale targets (availability p95 < 200ms for 100 rooms, booking create p95 < 500ms, 50 concurrent users). u2-room is simple CRUD on a small table; most NFR behaviour is inherited from the monolith's shared middleware. These questions cover only what the upstream artifacts leave open for this unit.

---

## Q1. [Developer] Room endpoint latency target

requirements.md sets no target for room endpoints themselves (NFR1.1 covers availability queries, NFR1.2 covers booking creation). What applies to `GET /rooms`, `GET /rooms/{id}` and the admin writes?

- **A. Room-derived target** — record a derived NFR1.4: room read endpoints p95 < 100ms, room writes p95 < 200ms, at pilot scale (≤10 rooms, 50 concurrent users), with the same measurement window as the inception targets.
- **B. Inherit the closest** — reuse NFR1.1's p95 < 200ms budget for all room endpoints, no separate number.
- **X. Other (please specify)**

**[Answer]:** **A. Room-derived target** — record a derived NFR1.4: room read endpoints p95 < 100ms, room writes p95 < 200ms, at pilot scale (≤10 rooms, 50 concurrent users), with the same measurement window as the inception targets.

---

## Q2. [Developer] Pagination guard (Q4 of functional design chose paginated room lists)

A pagination envelope can be abused with huge `pageSize` values.

- **A. Hard cap pageSize at 100** — requests above it are clamped to 100 (not an error); page beyond the last returns an empty list, not an error.
- **B. Reject with 400** — pageSize > 100 returns HTTP 400; clamping hides client mistakes.
- **C. No cap** — pilot scale makes it harmless.
- **X. Other (please specify)**

**[Answer]:** **A. Hard cap pageSize at 100** — requests above it are clamped to 100 (not an error); page beyond the last returns an empty list, not an error.

---

## Q3. [Operations] Observability for RoomUnit

The operation guardrails require at least one health metric and one error rate metric per new service or component.

- **A. Standard set, unit-scoped** — request-rate/latency histogram per room endpoint (health), HTTP 5xx rate per room endpoint (error), structured request logs including room_id, and a deactivation-conflict counter (409s from BR2.4). No distributed tracing — single monolith.
- **B. Minimal** — HTTP request counter and 5xx rate per endpoint only; no dedicated deactivation counter, no per-room logging.
- **C. Full tracing too** — A plus trace spans on room reads that cross into getBookings, ready for later u4-booking integration.
- **X. Other (please specify)**

**[Answer]:** **A. Standard set, unit-scoped** — request-rate/latency histogram per room endpoint (health), HTTP 5xx rate per room endpoint (error), structured request logs including room_id, and a deactivation-conflict counter (409s from BR2.4). No distributed tracing — single monolith.

---

## Q4. [Developer] Tech stack for this unit

The team practice says service Units build at the npm-workspaces monorepo paths (apps/api), reusing shared root configs, and u1-auth already built there.

- **A. Follow u1-auth's stack** — TypeScript in apps/api, same shared root configs (tsconfig, ESLint, Prettier), same database/ORM setup; u2-room adds its module inside apps/api.
- **B. Decide afresh** — treat this unit's stack as an independent choice and record the full decision here.
- **X. Other (please specify)**

**[Answer]:** **A. Follow u1-auth's stack** — TypeScript in apps/api, same shared root configs (tsconfig, ESLint, Prettier), same database/ORM setup; u2-room adds its module inside apps/api.

---

## Q5. [Security] Data protection specifics for the room table

Room data is non-personal (name, capacity, location). Any protection requirements beyond the shared JWT auth and admin-only writes?

- **A. None beyond the baseline** — room rows are public within the org; no field-level encryption, no PII handling; standard backups apply.
- **B. Restrict location detail** — treat building/floor data as internal-only (still in responses; just classified internal in any data inventory).
- **X. Other (please specify)**

**[Answer]:** **A. None beyond the baseline** — room rows are public within the org; no field-level encryption, no PII handling; standard backups apply.

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
