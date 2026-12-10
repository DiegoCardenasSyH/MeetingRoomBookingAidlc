**Collaborator:** aidlc-quality-agent
## Contribution

### Testing Posture Assessment

**Current draft position**: Test-after methodology with 80% line-coverage floor for `feature` scope (org default).

**Assessment**: For a greenfield meeting-room-booking system with workshop scope (22 stages, Unit-split Construction), the test-after default is pragmatic but carries risk for the core domain logic. The booking overlap prevention (P1), idempotency (P3), and cancellation flows are high-value, high-risk invariants where **test-first (TDD)** or **BDD** would pay off by forcing precise requirement clarification before implementation.

**Recommendation**: 
- Adopt **TDD for the booking domain layer** (overlap prevention, time-range validation, idempotency, cancellation) — these are pure business rules with clear pass/fail criteria
- Keep **test-after for infrastructure/adapters** (database, HTTP handlers, pagination, audit logging) where the contract is shaped by external systems
- This hybrid approach is common and acknowledged in the org defaults ("Methodology: test-after... affirmed at practices-discovery")

**BDD vs TDD for this domain**: The acceptance criteria (prevent overlapping bookings, allow cancellation) map naturally to Given/When/Then scenarios. BDD feature files would serve as living documentation for the domain rules (P1–P8) and align with M13 (user stories in GWT format). If the team affirms BDD, the test suite becomes the executable specification.

### Coverage Floor — Should 80% Apply?

**Current draft**: 80% line-coverage floor for `feature` scope (additive to selected Test Strategy).

**Assessment**: **Yes, 80% is appropriate but insufficient alone.** Line coverage is a weak proxy for domain-rule coverage. For this project, I recommend:

| Layer | Coverage Target | Rationale |
|-------|----------------|-----------|
| Domain logic (booking, overlap, cancellation) | **100% branch + mutation testing** | Core invariants; bugs here are user-visible and costly |
| API handlers / controllers | 80% line + contract tests | Integration surface; contract tests cover consumer expectations |
| Infrastructure (DB, pagination, audit) | 80% line | Standard floor; failures caught in integration tests |
| **Overall project** | **80% line (gate) + 100% domain branch (gate)** | Dual gate prevents "coverage theater" |

**Workshop scope nuance**: Since Construction splits into Units, each Unit should enforce its own domain-coverage gate. The first Unit (availability → booking → cancellation) must hit 100% domain branch coverage before the skeleton checkpoint.

### CI Quality Gate Design

**Current draft**: No explicit CI gate design in team-practices.md (defers to project config).

**Required gates for this project** (to be codified in `ci-pipeline` stage):

1. **Pre-merge (PR) gates**:
   - Lint + type-check (blocking)
   - Unit tests (blocking) — fast, < 30s
   - Domain branch coverage ≥ 100% (blocking)
   - Project line coverage ≥ 80% (blocking)
   - Contract tests against generated OpenAPI spec (blocking)

2. **Post-merge / main branch gates**:
   - Integration tests (blocking) — DB, external deps via Testcontainers
   - Mutation testing on domain layer (advisory, target ≥ 80% kill rate)
   - Performance baseline comparison (advisory — p95 latency, throughput)

3. **Release gates** (if CD to staging on merge):
   - Smoke test against deployed staging (blocking)
   - Schema migration dry-run (blocking)

**Tooling suggestions** (deferred until tech stack decision, but gate design is stack-agnostic):
- TypeScript/Node: Vitest + @vitest/coverage-v8 + StrykerJS for mutation
- Python: pytest + pytest-cov + mutmut
- Go: `go test -cover` + go-mutesting

### Test Patterns for Booking Domain

The discovered rules (P1–P8) imply specific test patterns that should be mandated:

| Rule | Test Pattern | Example Scenarios |
|------|--------------|-------------------|
| **P1 Overlap prevention (DB-level)** | **Property-based + concurrency tests** | - Concurrent booking requests for same room/time → only 1 succeeds<br>- Overlapping time ranges (start/end boundary, containment, adjacency)<br>- Timezone-aware overlap (if business hours span DST) |
| **P2 Time-range validation** | **Boundary-value + fuzz tests** | - start == end (reject), start > end (reject)<br>- Midnight boundaries, DST transitions<br>- Business hours enforcement (if configured) |
| **P3 Idempotent booking** | **Idempotency-key replay tests** | - Same key + same payload → same booking ID (200/201)<br>- Same key + different payload → 409 Conflict<br>- Key reuse after cancellation → 409 or new booking (design decision) |
| **P4 Audit log** | **Event-sourcing style verification** | - Every create/cancel/modify emits immutable event<br>- Event contains user, timestamp, room, time-range, correlation ID<br>- Query by user/room/time-range returns complete history |
| **P5 Modify = cancel + rebook** | **State-transition tests** | - Modify to non-overlapping slot → succeeds<br>- Modify to overlapping slot → 409, original booking intact<br>- Partial modify (time only, room only) → same validation |
| **P7 Pagination** | **Contract + load tests** | - `limit=0`, `limit=max+1`, `cursor=invalid` → 400<br>- Cursor stability across concurrent modifications<br>- 10k rooms → response < 200ms (NFR) |

**Test data strategy**: Use **testcontainers** for PostgreSQL (real DB, unique constraints exercised). Fixtures for room catalog; factories for booking requests. No shared mutable state between tests.

### Gaps the Interview Must Resolve

1. **Test strategy selection** (Gap #3 in evidence.md): The team must explicitly choose `feature` vs `mvp` vs `enterprise` scope — this determines whether 80% floor applies. For a workshop-scope greenfield, `feature` is likely correct but must be affirmed.

2. **Tech stack → test framework** (Gap #2): Test tooling, mutation testing availability, and Testcontainers support depend on language/runtime. This should be resolved in Contract Design but the *gate design* (what must pass) is stack-agnostic and can be affirmed now.

3. **BDD vs TDD vs test-after for domain layer**: The draft offers checkboxes but no recommendation. As QA, I recommend **TDD for domain, test-after for adapters** — this should be a proposed modification in team-practices.md.

4. **Mutation testing adoption**: Not in org defaults. For a booking system where overlap bugs are catastrophic, mutation testing on the domain layer is a high-value gate. Should be proposed as a mandated rule (M28).

5. **Contract testing scope**: With no external calendar integration (v1), contract tests are internal (API ↔ domain). If v2 adds calendar sync, consumer-driven contracts (Pact) become relevant. Decision: start with provider-side contract tests (OpenAPI validation), defer Pact.

6. **Performance baseline for CI**: NFR targets (latency, throughput) not yet defined. Need `nfr-requirements` stage output before CI can enforce performance gates. For now, gate is advisory.

7. **Observability stack → testability** (Gap #4): Health metrics (M25) require testable endpoints. Decision affects `/health` and `/metrics` implementation.

8. **Business hours / timezone** (Gap #8): Affects P2 validation test cases. Must be resolved before domain tests are written.

---

## Positions

| Item | Position | Rationale |
|------|----------|-----------|
| **team-practices.md §Testing Posture** — Org default (test-after, 80% floor) | **OBJECT** | Test-after is acceptable for adapters but **insufficient for domain invariants (P1, P3, P5)**. Propose: *Hybrid — TDD for booking domain layer (overlap, idempotency, cancellation, time validation); test-after for infrastructure/adapters.* |
| **team-practices.md §Testing Posture** — Coverage floor 80% line for `feature` | **AGREE with modification** | 80% line is fine as **project-wide floor** but **add**: *Domain layer (booking/overlap/cancellation) requires 100% branch coverage + mutation testing ≥ 80% kill rate as a separate blocking gate.* |
| **discovered-rules.md M6** — "Test files cover happy path + at least two error/edge cases per component" | **AGREE** | Minimum viable test design. For domain layer, expand to: *happy path + 3 error/edge cases (boundary, concurrency, invalid transition) + 1 property-based test.* |
| **discovered-rules.md P1** — DB-level overlap prevention | **AGREE** | **Critical**. Tests must verify the unique constraint / transactional check under concurrency. Unit tests alone cannot catch race conditions — require integration test with real DB + concurrent requests. |
| **discovered-rules.md P3** — Idempotent booking creation | **AGREE** | **Critical**. Add test requirement: *Idempotency key replay tests are mandatory in the domain test suite (not just integration).* |
| **discovered-rules.md P4** — Audit log booking events | **AGREE** | **Critical**. Add: *Audit events are part of the domain contract — test via event-store verification, not log scraping.* |
| **discovered-rules.md P7** — Paginate availability queries | **AGREE** | Add: *Pagination contract tests (cursor stability, limit bounds, ordering) are blocking gates.* |
| **evidence.md Gap #3** — Test strategy selection | **OBJECT to deferral** | Must be resolved **at this gate**. The `feature` scope assumption drives 80% floor; if team chooses `mvp` or `express`, floors change. Explicit affirmation required now. |
| **evidence.md Gap #8** — Business hours / timezone | **OBJECT to deferral** | Directly affects P2 validation test cases. Cannot write correct boundary tests without this decision. Must be resolved before `domain-design` stage. |
| **New proposal** — Mutation testing gate for domain layer | **PROPOSE as M28** | `M28: ALWAYS run mutation testing on domain layer (booking, overlap, cancellation) in CI — target ≥ 80% kill rate; failure blocks merge.` Rationale: Line coverage ≠ fault detection for business logic. |
| **New proposal** — Contract testing gate | **PROPOSE as M29** | `M29: ALWAYS validate API responses against OpenAPI contract in CI — schema mismatch blocks merge.` Rationale: Prevents drift between implementation and consumer expectations. |
| **New proposal** — Concurrency test mandate | **PROPOSE as M30** | `M30: ALWAYS include concurrent booking scenario tests for overlap prevention (P1) and idempotency (P3) using real database — single-threaded tests are insufficient.` Rationale: Race conditions are the primary failure mode for booking systems. |

---