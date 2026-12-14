# Risk and Sequencing Rationale — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Sequencing Heuristic**: Concurrent development of independent Units; unit-major iteration; no walking skeleton (skeleton stance: off)
> **Integration Branch**: `main` (GitHub Flow — feature branches from `main`, merge via Pull Request)

---

## Sequencing Strategy: Concurrent Independent Units

**Chosen heuristic**: **Concurrent dependency-ordered development**

Units with no dependency between them are developed concurrently by independent developers claiming them from the team pool. Dependent Units become claimable once their dependencies are complete. There is **no walking skeleton** (skeleton stance: off) — independent Units do not wait for a gated end-to-end slice.

### Why Concurrent Independent Development?

1. **Team ownership, dynamic claiming** — Units sit in a claimable pool; any developer takes an available Unit from their own workspace with their own AI agent. No pre-assignment, no developer blocked waiting for another.

2. **Parallel progress on independent Units** — U1 AuthUnit and U3 SchedulingUnit have no dependencies and can be developed concurrently from the start. U2 RoomUnit and U5 AuditUnit both depend only on U1 and can run concurrently after U1.

3. **No walking skeleton blocking independent Units** — Skeleton stance is off. U4 BookingUnit is not forced to be first with mocked dependencies. Each Unit develops against real dependencies once they are complete.

4. **Unit-major iteration with per-stage gate rhythm** — Each Unit goes through all applicable design stages and Code Generation with human approval at each stage checkpoint. Maximum feedback frequency per Unit.

### Concurrency Order

| Order | Concurrency Set | Units | Start Condition | Rationale |
|-------|-----------------|-------|-----------------|-----------|
| 1 | Set 1 | U1 AuthUnit, U3 SchedulingUnit | Immediately (no dependencies) | Both foundational, no runtime deps between them |
| 2 | Set 2 | U2 RoomUnit, U5 AuditUnit | After U1 complete | Both depend only on U1; can run concurrently |
| 3 | Set 3 | U4 BookingUnit | After U1 + U2 + U3 + U5 complete | Depends on all other Units; integrates everything |

### Comparison with Alternative Heuristics

| Heuristic | Order | Pros | Cons | Why Rejected |
|-----------|-------|------|------|--------------|
| **Concurrent independent Units** (chosen) | U1+U3 → U2+U5 → U4 | Max parallelism; team ownership; dynamic claiming; no walking skeleton gate | Requires dependency tracking | **Selected** — best for team ownership model with independent developers |
| **Walking skeleton first** | U4 (mocked) → U1 → U2 → U3 → U5 | Validates core journey early | Mocks create integration risk; skeleton gate blocks independent Units | Rejected — skeleton stance is off; blocks concurrent development |
| **Risk-first (WSJF)** | U3 → U1 → U4 → U5 → U2 | Highest technical risk first | Serial; delays user value; developer pre-assignment implied | Rejected — conflicts with concurrent team ownership |
| **Foundation-first (topological)** | U1 → U3 → U2 → U5 → U4 | Safest dependency order | Serial; no parallelism; delays core journey | Rejected — conflicts with concurrent development |

---

## Bolt Granularity: One Unit per Bolt

**Chosen**: One Bolt per Unit, concurrent where DAG allows.

### Rationale

1. **Finest checkpoint granularity** — Each Unit gets its own verified completion checkpoint (unit-major iteration). Maximum feedback frequency.

2. **Clear ownership and Definition of Done** — Each Bolt has a single primary Unit with unambiguous DoD.

3. **Enables concurrent development** — Independent Units (U1, U3) can be developed simultaneously by different developers.

4. **Matches workshop scope** — 5 Units = 5 Bolts = manageable checkpoint count.

---

## Risk Register

| # | Risk | Likelihood | Impact | Mitigation | Unit(s) Addressing |
|---|------|------------|--------|------------|-------------------|
| **R1** | **Overlap prevention correctness** — SchedulingKernel logic diverges from DB exclusion constraint; double-bookings slip through | High | Critical | 1. TDD for SchedulingKernel (100% coverage)<br>2. Dual enforcement: app check + DB constraint<br>3. Integration test: concurrent booking attempts | U3 (library), U4 (BookingUnit) |
| **R2** | **Idempotency + transaction integrity** — Booking create + audit not atomic; duplicate bookings or missing audit entries | Medium | Critical | 1. Same DB transaction for booking insert + audit log<br>2. DB unique constraint on idempotency_key<br>3. Integration test: same key twice → same booking | U4 (BookingUnit), U5 (AuditUnit) |
| **R3** | **Dependency transition** — Mock-to-real transition eliminated (skeleton off); U4 integrates with real U1/U2/U3/U5 only after all complete | Medium | High | 1. U4 waits for all deps before claiming<br>2. Contract tests against OpenAPI spec<br>3. Interface versioning per contract-summary.md | U4 (BookingUnit) |
| **R4** | **Authentication + authorization model** — JWT validation bypassed, role escalation, token replay | Low | Critical | 1. Middleware on every protected endpoint<br>2. Short access token expiry + refresh rotation<br>3. Rate limiting on auth endpoints<br>4. Security headers (CSP, HSTS, etc.) | U1 (AuthUnit) |
| **R5** | **Availability query performance** — p95 < 200ms for 100 rooms not met | Low | Medium | 1. Indexed queries (room_id, tsrange)<br>2. Availability computed via SchedulingKernel (in-memory)<br>3. Load test deferred to Operation phase | U3 (SchedulingUnit), U4 (BookingUnit) |
| **R6** | **Audit immutability + compliance** — Audit log tampered, entries missing, pagination broken | Low | High | 1. Append-only repository (no update/delete)<br>2. Same TX as booking → strong consistency<br>3. Admin-only access with filters<br>4. Correlation via idempotencyKey + booking_id | U5 (AuditUnit) |
| **R7** | **External dependency: DB provisioning** — PostgreSQL not ready for staging/prod | Medium | High | 1. Local/testcontainer DB for development<br>2. Mock DB for early unit tests<br>3. Infrastructure as Code for repeatable provisioning | All Units (external-dependency-map.md) |
| **R8** | **Tech stack undecided** — Contract Design hasn't chosen language/framework | High | Medium | 1. Deferred to Contract Design (completed)<br>2. Architecture is language-agnostic (components, contracts)<br>3. SchedulingUnit pure functions portable | N/A (pre-Construction) |

---

## Deviation from Topological Order

The topological order from the DAG would be: **U1 → U3 → U2 → U5 → U4**

Our chosen concurrent order: **Set 1: U1 + U3 (concurrent) → Set 2: U2 + U5 (concurrent, after U1) → Set 3: U4 (after all deps)**

### Justified Deviations

| Deviation | Topological Position | Our Position | Justification |
|-----------|---------------------|--------------|---------------|
| **U3 alongside U1** | U3 after U1 in strict topology | **Set 1 concurrent** | U3 has no runtime dependencies; pure library; can be developed concurrently with U1 |
| **U5 alongside U2** | U5 after U1 (same level as U2) | **Set 2 concurrent** | Both depend only on U1; no dependency between U2 and U5 |
| **U4 last** | U4 last in topology (depends on all) | **Set 3 last** | U4 integrates all other Units; must wait for U1+U2+U3+U5 complete |

No walking-skeleton deviation needed — skeleton stance is off, so U4 is not forced first with mocks.

---

## Confidence Hypotheses Summary

| Bolt | Hypothesis | How Validated |
|------|------------|---------------|
| U1 | Authentication foundation solid: JWT issue/validate/refresh, roles extracted, admin protected | Login → access protected → refresh → admin 403 for employee |
| U3 | Pure scheduling logic 100% correct: business hours, overlap, availability, adjacent bookings | 100% unit test coverage (TDD); all edge cases tested |
| U2 | Room catalog manageable by admins, queryable by employees; soft-delete protects bookings | Admin CRUD → employee query → soft-delete blocked by booking → delete after cancel |
| U5 | Audit trail immutable, transactionally consistent, admin-queryable | Booking create/cancel → audit entries in same TX; filters work; employee 403 |
| U4 | Core booking flow works end-to-end: availability → book → cancel, overlap rejected (409), cancelled slot immediately available | Manual demo: availability → book (409 on conflict) → cancel → slot free |

---

## Traceability

- **Upstream**: unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md, contract-summary.md, team-practices.md
- **Downstream**: bolt-plan.md, team-allocation.md, external-dependency-map.md
- **Heuristic References**: Cockburn (Walking Skeleton — not applied, skeleton off), Reinertsen (WSJF — rejected), Boehm (Spiral Model — rejected)
