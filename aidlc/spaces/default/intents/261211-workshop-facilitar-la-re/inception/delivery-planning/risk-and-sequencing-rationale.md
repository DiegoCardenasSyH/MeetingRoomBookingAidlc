# Risk and Sequencing Rationale — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Sequencing Heuristic**: Walking skeleton first → one Unit per Bolt (serial)

---

## Sequencing Strategy: Walking Skeleton First

**Chosen heuristic**: **Walking skeleton first** (Cockburn, *Crystal Clear*)

The first Bolt delivers the smallest working end-to-end slice through the relevant integration points. This validates the architecture before adding features.

### Why Walking Skeleton First?

1. **Validates the core user journey immediately** — The booking flow (check availability → book → cancel) is the product's entire value proposition. If this doesn't work, nothing else matters.

2. **Exercises the highest-risk integration points first**:
   - U4 BookingUnit ↔ U3 SchedulingKernel (overlap prevention)
   - U4 BookingUnit ↔ U5 AuditUnit (same-transaction audit)
   - U4 BookingUnit ↔ U1 AuthUnit (token validation on every request)
   - DB exclusion constraint + application-level check (dual enforcement)

3. **De-risks the mock-to-real transition** — Bolt 1 uses mocked U2 RoomUnit. Bolts 2-3 replace mocks with real implementations. This separation isolates integration risk.

4. **Early feedback on NFRs** — Bolt 1 tests overlap prevention (NFR3.2), idempotency (FR3.8), and audit consistency (NFR2.4) under real transaction semantics.

### Post-Skeleton Ordering: Risk-First (Implicit)

After Bolt 1, the remaining Bolts follow **risk-first** ordering (Boehm, Spiral Model) — tackling highest-uncertainty work early:

| Order | Bolt | Unit | Risk Addressed |
|-------|------|------|----------------|
| 2 | Bolt 2 | U1 AuthUnit | Auth correctness — foundation for all protected endpoints; token refresh, role extraction |
| 3 | Bolt 3 | U2 RoomUnit | Room catalog integration — replaces mocks; soft-delete conflict logic |
| 4 | Bolt 4 | U3 SchedulingUnit | Pure logic correctness — 100% TDD coverage; consumed by U4 at build time |
| 5 | Bolt 5 | U5 AuditUnit | Audit consistency — transactional coupling with U4; compliance |

---

## Comparison with Alternative Heuristics

| Heuristic | Order | Pros | Cons | Why Rejected |
|-----------|-------|------|------|--------------|
| **Walking skeleton first** (chosen) | U4 → U1 → U2 → U3 → U5 | Validates core journey first; de-risks integration; early NFR feedback | Mocks in Bolt 1 | **Selected** — best for workshop scope |
| **Risk-first (WSJF)** | U3 → U1 → U4 → U5 → U2 | Highest technical risk first (scheduling, auth) | Delays user value; U4 needs U1/U3/U5 | Rejected — user value delayed too long |
| **Value-first** | U4 → U2 → U1 → U5 → U3 | Highest user value first | U4 needs auth + scheduling + audit | Rejected — dependencies not respected |
| **Foundation-first (topological)** | U1 → U3 → U2 → U5 → U4 | Safest dependency order | Core journey last; no early integration test | Rejected — classic waterfall trap |
| **Hybrid** | U4 (skeleton) → WSJF for rest | Best of both | More complex to explain | Rejected — explicit risk-first post-skeleton is simpler |

---

## Bolt Granularity: One Unit per Bolt (After Skeleton)

**Chosen**: Walking skeleton as Bolt 1 (U4 with mocks), then one Unit per Bolt

### Rationale

1. **Finest checkpoint granularity** — Each Unit gets its own verified completion checkpoint (unit-major iteration). Maximum feedback frequency.

2. **Clear ownership and Definition of Done** — Each Bolt has a single primary Unit with unambiguous DoD.

3. **Matches workshop scope** — 5 Units = 5 Bolts = manageable checkpoint count for a facilitated session.

4. **Enables learning per Unit** — Each Bolt's retrospective feeds into the next (unit-major with checkpoints).

### Alternative Considered: Bundle Related Units

| Bundle | Units | Pros | Cons |
|--------|-------|------|------|
| Foundation | U1 + U3 | Auth + scheduling together | U3 is library (build-time); different iteration cadence |
| Core | U4 + U5 | Booking + audit in same TX | Audit is separate concern (compliance); different team in enterprise |
| Rooms | U2 alone | Already single Unit | N/A |

**Decision**: One Unit per Bolt after skeleton. Simpler, more checkpoints, clearer traceability.

---

## Risk Register

| # | Risk | Likelihood | Impact | Mitigation | Bolt(s) Addressing |
|---|------|------------|--------|------------|-------------------|
| **R1** | **Overlap prevention correctness** — SchedulingKernel logic diverges from DB exclusion constraint; double-bookings slip through | High | Critical | 1. TDD for SchedulingKernel (100% coverage)<br>2. Dual enforcement: app check + DB constraint<br>3. Integration test: concurrent booking attempts | Bolt 1 (U3+U4), Bolt 4 (U3 library) |
| **R2** | **Idempotency + transaction integrity** — Booking create + audit not atomic; duplicate bookings or missing audit entries | Medium | Critical | 1. Same DB transaction for booking insert + audit log<br>2. DB unique constraint on idempotency_key<br>3. Integration test: same key twice → same booking | Bolt 1 (U4+U5), Bolt 5 (U5) |
| **R3** | **Walking skeleton integration** — Mock-to-real transition for U2 RoomUnit breaks availability/booking flow | Medium | High | 1. Mock interface matches real RoomComponent contract<br>2. Bolt 3 integration tests verify U4→U2 calls<br>3. Contract tests against OpenAPI spec | Bolt 1 (mocks), Bolt 3 (real U2) |
| **R4** | **Authentication + authorization model** — JWT validation bypassed, role escalation, token replay | Low | Critical | 1. Middleware on every protected endpoint<br>2. Short access token expiry + refresh rotation<br>3. Rate limiting on auth endpoints<br>4. Security headers (CSP, HSTS, etc.) | Bolt 2 (U1) |
| **R5** | **Availability query performance** — p95 < 200ms for 100 rooms not met | Low | Medium | 1. Indexed queries (room_id, tsrange)<br>2. Availability computed via SchedulingKernel (in-memory)<br>3. Load test deferred to Operation phase | Bolt 1 (U4), Bolt 4 (U3) |
| **R6** | **Audit immutability + compliance** — Audit log tampered, entries missing, pagination broken | Low | High | 1. Append-only repository (no update/delete)<br>2. Same TX as booking → strong consistency<br>3. Admin-only access with filters<br>4. Correlation via idempotencyKey + booking_id | Bolt 1 (U5), Bolt 5 (U5) |
| **R7** | **External dependency: DB provisioning** — PostgreSQL not ready for staging/prod | Medium | High | 1. Local/testcontainer DB for development<br>2. Mock DB for early unit tests<br>3. Infrastructure as Code for repeatable provisioning | All Bolts (external-dependency-map.md) |
| **R8** | **Tech stack undecided** — Contract Design hasn't chosen language/framework | High | Medium | 1. Deferred to Contract Design (completed)<br>2. Architecture is language-agnostic (components, contracts)<br>3. SchedulingUnit pure functions portable | N/A (pre-Construction) |

---

## Deviation from Topological Order

The topological order from the DAG would be: **U1 → U3 → U2 → U5 → U4**

Our chosen order: **U4 (with mocks) → U1 → U2 → U3 → U5**

### Justified Deviations

| Deviation | Topological Position | Our Position | Justification |
|-----------|---------------------|--------------|---------------|
| **U4 (BookingUnit) first** | Last (depends on U1, U2, U3, U5) | **Bolt 1** (with mocks) | Walking skeleton validates core journey + highest-risk integrations first. Mocks break runtime deps on U2. Build-time dep on U3 satisfied by library link. U1/U5 needed but minimal (token validation, audit logging) — can be stubbed for skeleton. |
| **U3 (SchedulingUnit) later** | Early (no runtime deps) | Bolt 4 | U3 is a library consumed at build time by U4. Bolt 1 links U3 at compile time. Bolt 4 validates U3 independently with 100% TDD coverage. No runtime ordering constraint. |
| **U5 (AuditUnit) last** | Before U4 (U4 depends on U5) | Bolt 5 | Bolt 1 uses U5 for audit logging (same TX). Bolt 5 validates U5 independently with full admin query API. U5's only runtime dep is U1 (admin auth). |

**PRACTICES_OVERRIDE**: The team practices affirm walking skeleton first for this scope. The bolt-plan marker on U4 as walking skeleton aligns with practices. No override needed.

---

## Confidence Hypotheses Summary

| Bolt | Hypothesis | How Validated |
|------|------------|---------------|
| 1 | Core booking flow works end-to-end with mocked rooms; overlap prevention + audit + idempotency hold | Manual demo: availability → book (409 on conflict) → cancel → slot free |
| 2 | Auth foundation solid: tokens issue/validate, roles extracted, admin protected | Login → access protected → refresh → admin 403 for employee |
| 3 | Room catalog manageable by admins, queryable by employees; soft-delete protects bookings | Admin CRUD → employee query → soft-delete blocked by booking → delete after cancel |
| 4 | Pure scheduling logic 100% correct: business hours, overlap, availability, adjacent bookings | 100% unit test coverage (TDD); all edge cases tested |
| 5 | Audit trail immutable, transactionally consistent, admin-queryable | Booking create/cancel → audit entries in same TX; filters work; employee 403 |

---

## Traceability

- **Upstream**: unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md, contract-summary.md, team-practices.md
- **Downstream**: bolt-plan.md, team-allocation.md, external-dependency-map.md
- **Heuristic References**: Cockburn (Walking Skeleton), Reinertsen (WSJF/CD3), Boehm (Spiral Model / Risk-First)