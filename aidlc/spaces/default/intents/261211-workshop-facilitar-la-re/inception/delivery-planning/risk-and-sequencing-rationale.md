# Risk & Sequencing Rationale — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Why this Bolt order? Economic reasoning behind the sequence.

---

## Sequencing Heuristic

**Chosen**: Walking skeleton first (explicit in Q1A), then risk-first for remaining Bolts.

**Alternatives Considered**:
| Heuristic | Why Not Chosen |
|-----------|----------------|
| Pure WSJF (risk-first from start) | Delays end-to-end user value; walking skeleton proves integration early |
| Value-first | Overlaps with walking skeleton; U4 is highest value anyway |
| Foundation-first (topological: U1→U2→U3→U5→U4) | Defers user-facing value to Bolt 5; high integration risk late |
| Hybrid (walking skeleton + WSJF) | **Chosen implicitly** — walking skeleton first, then risk-ordered |

---

## Risk-First Ordering for Post-Skeleton Bolts

After Bolt 1 (walking skeleton), remaining Bolts ordered by **risk reduction per unit of work**:

| Bolt | Unit | Primary Risk Addressed | Risk Reduction Value | Effort (Relative) | Rationale |
|------|------|------------------------|---------------------|-------------------|-----------|
| 2 | U1 AuthUnit | AuthZ/AuthN model correctness; token security | **High** — All protected endpoints depend on this | M | Security foundation. If auth is wrong, everything downstream is compromised. Early fix prevents cascade. |
| 3 | U3 SchedulingUnit | Overlap prevention correctness (core domain invariant) | **Highest** — Business-critical: double bookings = data corruption | S | Pure logic, TDD from scratch. 100% test coverage achievable. Zero runtime deps = fast feedback. |
| 4 | U2 RoomUnit | Mock-to-real integration (U4 depends on U2) | **Medium-High** — Walking skeleton used mocks; real integration must work | S | Simple CRUD + queries. Depends on U1 (done in Bolt 2). Replaces Bolt 1 mocks. |
| 5 | U5 AuditUnit | Audit immutability + transactional consistency | **Medium** — Compliance; failure = audit gaps but not functional break | M | Append-only, same-TX as booking. Depends on U1 (done). Integrates with U4 (Bolt 1). |

---

## Risk Matrix (Top Risks from Q5)

| Risk | Bolt(s) Tackling | Mitigation in Plan |
|------|------------------|-------------------|
| **Overlap prevention correctness** (SchedulingUnit + DB exclusion constraint) | Bolt 3 (U3) + Bolt 1 (U4) | U3 pure functions with 100% TDD coverage; DB exclusion constraint as 2nd line of defense in Bolt 1 |
| **Idempotency + transaction integrity** (Booking create + audit same TX) | Bolt 1 (U4) + Bolt 5 (U5) | Idempotency key unique constraint in Bolt 1; audit in same TX verified in Bolt 5 integration test |
| **Walking skeleton integration** (mock-to-real U2 transition) | Bolt 1 (mocks) → Bolt 4 (real) | Bolt 1 proves flow with mocks; Bolt 4 replaces mocks with real U2 calls; integration test in Bolt 4 |

---

## Confidence Hypotheses per Bolt

| Bolt | Confidence Hypothesis | How Verified |
|------|----------------------|--------------|
| **1 (U4)** | Core booking flow works end-to-end with real Auth, Scheduling, Audit — even with mocked Rooms | Verification command runs all tests; manual demo: availability → book → cancel |
| **2 (U1)** | Auth tokens issue/validate correctly; roles enforce 403/401; refresh rotates | Unit tests + integration test against protected endpoints from Bolt 1 |
| **3 (U3)** | Scheduling logic mathematically correct: no overlaps, business hours enforced, adjacent allowed | 100% unit test coverage (TDD); property-based tests for overlap edge cases |
| **4 (U2)** | Room catalog complete; admin CRUD + employee queries; mocks replaced seamlessly | Integration test: U4 availability/booking calls real U2; seed script verified |
| **5 (U5)** | Audit trail immutable and consistent; every booking action logged in same TX | Integration test: booking create/cancel → audit entry visible in `GET /audit` |

---

## Economic Reasoning (WSJF-style, post-skeleton)

Even though formal WSJF not chosen (Q1A), the implicit scoring for Bolts 2-5:

| Bolt | User-Business Value | Time Criticality | Risk Reduction | Job Size | Implicit Score |
|------|---------------------|------------------|----------------|----------|----------------|
| 2 (U1) | 80 (all features need auth) | 90 (blocks Bolts 3-5) | 90 (security) | 50 (M) | **5.2** |
| 3 (U3) | 70 (core domain) | 60 (internal) | 100 (correctness) | 30 (S) | **7.7** |
| 4 (U2) | 60 (room mgmt) | 70 (unblocks U4 real) | 70 (integration) | 30 (S) | **6.7** |
| 5 (U5) | 50 (compliance) | 40 (late) | 60 (audit gaps) | 50 (M) | **3.0** |

**Order**: U3 (7.7) > U2 (6.7) > U1 (5.2) > U5 (3.0) — **but U1 must go first** because U2, U3, U5 all depend on it. So practical order: U1 → U3 → U2 → U5.

This matches the plan: **Bolt 2 = U1, Bolt 3 = U3, Bolt 4 = U2, Bolt 5 = U5**.

---

## Deviation from Topological Order

**Topological order**: U1 → U2 → U3 → U5 → U4 (or U1 → U3 → U2 → U5 → U4)

**Our order**: U4 (walking skeleton, mocked) → U1 → U3 → U2 → U5

**Justification for deviation**:
1. **Walking skeleton (U4) first** — Proves end-to-end integration early. The mock-for-U2 decision is explicit and bounded (Bolt 1 only).
2. **U1 before U2/U5** — Topological requirement (both depend on U1). Satisfied.
3. **U3 before U2** — U3 has no deps, U2 depends on U1. U3 is smaller (S vs S) but higher risk reduction (overlap logic). Doing U3 early validates the core algorithm before U2's integration.
4. **U5 last** — Lowest risk reduction score, depends only on U1 (done in Bolt 2). Compliance can wait until functional core is solid.

**No DAG violations**: All dependencies respected at build time. Bolt 1's mock is a deliberate, documented exception resolved in Bolt 4.

---

## Walking Skeleton vs. Regular Bolt

| Aspect | Walking Skeleton (Bolt 1) | Regular Bolts (2-5) |
|--------|---------------------------|---------------------|
| **Approval** | Human skeleton checkpoint required | Standard Construction checkpoint |
| **Verification** | Real end-to-end demo (availability → book → cancel) | Unit + integration tests + DoD |
| **Mocks Allowed** | Yes — U2 RoomUnit mocked | No — real integrations only |
| **Scope** | Single Unit (U4) + its real deps (U1, U3, U5) | One Unit each, full implementation |
| **Value** | Proves architecture hangs together | Delivers complete, production-ready Units |

---

## Completion

:calendar: **Risk & Sequencing Rationale complete**

**Key message**: Walking skeleton first de-risks integration; then risk-first ordering (Auth → Scheduling → Rooms → Audit) tackles correctness-critical domain logic before admin features. Topological constraints respected except for bounded mock in Bolt 1.