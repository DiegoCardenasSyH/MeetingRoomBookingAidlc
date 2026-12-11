# Contract Design — Follow-up Questions (Ambiguity Resolution)

> **Stage**: Contract Design (Inception)
> **Purpose**: Resolve ambiguities from initial answers before generating contract-summary.md

---

## Ambiguity 1: AuditEvent Envelope (Q6B)

**Your answer**: Minimal envelope — just the payload

**Issue**: The two event types have different payload shapes:
- `BookingCreated`: `{ booking_id, room_id, user_id, start_time, end_time, idempotency_key }`
- `BookingCancelled`: `{ booking_id, room_id, user_id, start_time, end_time, cancelled_by, reason? }`

Without an `event_type` field, consumers cannot programmatically distinguish event types except by inspecting payload shape (presence of `idempotency_key` vs `cancelled_by`). This is fragile for:
- Audit log consumers that need to filter/aggregate by event type
- Future event types (e.g., `BookingModified`)
- Schema evolution

**Options**:
- [x] **Add `event_type` to payload** — `BookingCreated` / `BookingCancelled` as explicit field
- [ ] **Add envelope** — `{ event_type, timestamp, payload }` (minimal metadata)
- [ ] **Keep as-is** — discriminate by payload shape (document this clearly)

[Answer]: Add `event_type` to payload

---

## Ambiguity 2: DB Independence vs PostgreSQL Exclusion Constraint (Q7B vs NFR3.2)

**Your answer**: Contracts must not depend on DB-specific features

**Conflict**: Requirements NFR3.2 states: "DB unique constraint enforces overlap prevention at storage layer" — this uses PostgreSQL's `EXCLUDE USING gist (room_id WITH =, tsrange(start_time, end_time) WITH &&)` which is PostgreSQL-specific.

The `SchedulingKernel.checkOverlap` contract (U3 → U4) currently implies a pure function, but the implementation may rely on this DB constraint for correctness.

**Options**:
- [x] **Abstract in contract** — `checkOverlap` returns `Conflict | null`; implementation uses DB constraint internally (contract hides DB detail)
- [ ] **Split contract** — `checkOverlap` (pure, in-memory) + `enforceOverlapConstraint` (DB-specific, called at persistence layer)
- [ ] **Accept DB dependency** — document that SchedulingKernel requires PostgreSQL for overlap enforcement

[Answer]: Abstract in contract

---

## Ambiguity 3: Semantic Versioning Per Unit in Monolith (Q3A)

**Your answer**: Semantic versioning per unit

**Clarification needed**: In a monolith with in-process calls and shared build, "semantic versioning per unit" typically means:
- Each unit publishes its interface as a separate package/module with its own version
- Consumers declare dependency on specific versions
- Breaking changes require version bump + consumer migration

But since all units compile together in one artifact, this adds complexity. Typical monolith approaches:
1. **Single version** — all units versioned together (simpler)
2. **Interface segregation** — stable interfaces, new interfaces added alongside old
3. **Semantic versioning per unit** — as you chose (more ceremony, clearer boundaries)

**Question**: Do you want to implement this as:
- [ ] **Separate packages** — each unit in its own npm/cargo/maven module with independent version
- [x] **Interface versions in code** — TypeScript interfaces / Rust traits with version suffixes (`AuthServiceV1`, `AuthServiceV2`)
- [ ] **Document only** — versioning policy documented, but single deployable version at build time

[Answer]: Interface versions in code

---

## Ambiguity 4: Rate Limiting in Contract (Q7C)

**Your answer**: It appears in the contract regardless of enforcement point

**Clarification**: Rate limiting (10 req/min/user on booking endpoints) can be enforced at:
- **API Gateway** (e.g., Kong, AWS API Gateway, nginx) — outside the monolith
- **In-unit middleware** — inside BookingUnit/AuthUnit
- **Both** — defense in depth

If in the OpenAPI spec, what exactly appears?
- [x] **Response headers only** — `X-RateLimit-Limit: 10`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- [ ] **Extension field** — `x-rate-limit: { limit: 10, window: "60s", scope: "user" }` on relevant operations
- [ ] **Both** — headers at runtime, extension in spec for documentation

[Answer]: Response headers only

---

## Ambiguity 5: Holiday Calendar in Business Hours Contract (Q7A)

**Your answer**: The contract should expose both (daily schedule + holiday calendar)

**Detail needed**: What operations does the holiday calendar need?
- [ ] **Read-only** — `GET /config/business-hours/holidays` returns list of dates
- [ ] **Admin CRUD** — `POST/PUT/DELETE /config/business-hours/holidays` for admin management
- [x] **ConfigComponent owns it** — same as business hours (admin writes, domain reads)
- [ ] **Separate HolidayComponent** — if holidays are complex (recurring, regional)

[Answer]: ConfigComponent owns it

---

## Instructions

Replace each `[Answer]:` with your choice (letter or full text). These are the last clarifications needed before I generate the formal `contract-summary.md` with OpenAPI/AsyncAPI specs.