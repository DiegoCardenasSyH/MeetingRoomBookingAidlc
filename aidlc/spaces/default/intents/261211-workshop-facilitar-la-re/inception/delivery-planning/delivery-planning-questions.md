# Delivery Planning Questions — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Plan Bolt sequence, team allocation, risk rationale, and external dependencies
> **Inputs**: Requirements, User Stories (21), Mockups, Components, Units (5), Contract Summary, Team Practices

---

## Context Summary

**Units (5)**: AuthUnit (U1), RoomUnit (U2), SchedulingUnit (U3), BookingUnit (U4), AuditUnit (U5)
**Deployment**: Monolithic — all units compile to single artifact
**Walking Skeleton**: OFF (skeleton stance: off — no gated skeleton; independent Units develop without blocking)
**Scope**: Workshop (22 stages, splits into Units)
**Team Practices**: GitHub Flow (main as integration branch), TDD for domain layer, 80% coverage, staging on merge to main / production manual approval
**Team Model**: Team ownership; Units claimed dynamically from own workspace with own AI agent; no pre-assignment; leader coordinates plan but does not take first Unit
**Construction Iteration**: unit-major
**Unit Gate Rhythm**: per-stage

**User Stories**: 21 stories (14 Must Have, 6 Should Have, 1 Could Have)
- Epic 1: Authentication (3 stories) → U1
- Epic 2: Room Catalog (4 stories) → U2
- Epic 3: Availability (2 stories) → U4 (+ U3 library)
- Epic 4: Booking (5 stories) → U4 (+ U3 library)
- Epic 5: Cancellation (3 stories) → U4, U5
- Epic 6: Admin/Audit (4 stories) → U1, U4, U5

**Dependency DAG** (from unit-of-work-dependency.md):
- U1 (AuthUnit): No deps — foundational
- U2 (RoomUnit): Depends on U1 (admin auth)
- U3 (SchedulingUnit): No runtime deps (library, build-time link to U4)
- U4 (BookingUnit): Depends on U1, U2, U3, U5
- U5 (AuditUnit): Depends on U1 (admin auth)

**Concurrency Sets**:
- Set 1 (immediate): U1 AuthUnit, U3 SchedulingUnit (no dependencies)
- Set 2 (after U1): U2 RoomUnit, U5 AuditUnit (depend only on U1)
- Set 3 (after U1+U2+U3+U5): U4 BookingUnit (depends on all)

---

## Questions

### Q1: Bolt Sequencing Strategy

How should we order the Bolts through the DAG? Each Bolt is one Construction pass per Unit.

**A. Primary sequencing heuristic:**
- [ ] **Walking skeleton first** — U4 BookingUnit (with mocks) as Bolt 1; proves end-to-end integration; then U2, U5, U1 polish
- [ ] **Risk-first (WSJF)** — Score each Unit by (value + urgency + risk-reduction) / size; highest score first
- [ ] **Value-first** — Ship highest user-value Units first (U4 BookingUnit core flow)
- [ ] **Foundation-first** — U1 → U2 → U3 → U5 → U4 (topological order, safer but serial)
- [x] **Concurrent independent Units** — U1+U3 concurrent (Set 1), then U2+U5 concurrent (Set 2, after U1), then U4 (Set 3, after all deps). Team ownership; dynamic claiming; no walking skeleton.
- [Done]: Concurrent independent Units (E) — skeleton stance off; team ownership; dynamic Unit claiming; per-stage gate rhythm; main as integration branch

**B. Bolt granularity:**
- [x] **One Unit per Bolt** — U1, U2, U3, U4, U5 as separate Bolts (finest granularity, most checkpoints)
- [ ] **Bundle related Units** — e.g., U1+U3 (foundational), U2 (rooms), U4 (core), U5 (audit)
- [ ] **Walking skeleton as Bolt 1 (U4 with mocks)**, then one Unit per Bolt
- [ ] **Custom** — describe in answer
- [Done]: One Unit per Bolt (A) — unit-major iteration; one Bolt per Unit; concurrent where DAG allows

**C. Walking Skeleton confirmation:**
- [x] **Walking skeleton is OFF** — skeleton stance: off. No gated skeleton checkpoint. Independent Units develop concurrently without waiting for an end-to-end slice.
- [Done]: Confirmed — walking skeleton off per team decision; no skeleton gate blocks independent Units

---

### Q2: Scoring Model (if WSJF or formal model chosen)

Not applicable — concurrent independent Units sequencing chosen in Q1A, not WSJF.

---

### Q3: Parallel Bolt Execution

Can multiple Bolts run concurrently, or must they be serial?

**A. Execution model:**
- [ ] **Serial (one Bolt at a time)** — each Bolt fully verified before next starts
- [x] **Concurrent where DAG allows** — Set 1 (U1+U3) and Set 2 (U2+U5) run concurrently; Set 3 (U4) after all deps
- [ ] **Swarm mode** — AI agents build in parallel with human oversight (requires `Construction Execution: swarm`)
- [Done]: Concurrent where DAG allows (B) — Set 1 (U1+U3) immediate; Set 2 (U2+U5) after U1; Set 3 (U4) after all deps. Unit-major iteration; team ownership; dynamic claiming.

**B. If concurrent: developer claiming per Bolt:**
Developers claim Units dynamically from the team pool as they become available. No pre-assignment. Leader coordinates plan but does not take first Unit.
- [Done]: Team ownership; dynamic Unit claiming; leader coordinates but does not take first Unit; each developer works in own workspace with own AI agent

---

### Q4: External Dependencies & Gated Items

Are there any external blockers (APIs, data, approvals, other teams) that could delay Bolts?

| Dependency | Owner | ETA / Lead Time | Blocks Unit(s) | Mitigation if Slips |
|------------|-------|-----------------|----------------|---------------------|
| PostgreSQL database provisioning | Infra/Platform team | 1-2 days (staging), 3-5 days (prod) | All Units (U1-U5 require DB) | Use local/testcontainer DB for development; mock DB for early unit tests |
| JWT signing key management | Security/Platform | 1 day | U1 AuthUnit, all protected endpoints | Generate dev keys locally; rotate via secrets manager in staging/prod |
| Business hours configuration (timezone, holidays) | Product/Admin | At deploy | U3 SchedulingUnit, U4 BookingUnit | Default to Mon-Fri 08:00-18:00 UTC; configurable at runtime |
| Admin user provisioning | IT/Identity team | 1-2 days | U1 AuthUnit (admin login), U2 RoomUnit (admin CRUD), U5 AuditUnit (admin queries) | Seed admin user in dev; SSO integration deferred |

**Examples**: Database provisioning, identity provider setup, security review, compliance sign-off, third-party API access, infrastructure provisioning.

---

### Q5: Top Risk Items

What are the top 3 risks you want tackled early (in early Bolts)?

- [x] **Overlap prevention correctness** (SchedulingUnit logic + DB exclusion constraint) — highest domain risk
- [x] **Idempotency + transaction integrity** (BookingUnit create + audit same TX) — data integrity risk
- [ ] **Authentication + authorization model** (JWT, roles, token refresh) — security risk
- [ ] **Availability query performance** (p95 < 200ms for 100 rooms) — NFR risk
- [ ] **Walking skeleton integration** (mock-to-real transition for U2) — integration risk
- [ ] **Audit immutability + compliance** — regulatory risk
- [ ] **Other** — describe
- [Done]: Top 3 risks: 1) Overlap prevention correctness (SchedulingUnit + DB constraint), 2) Idempotency + transaction integrity (BookingUnit create + audit in same TX), 3) Dependency transition (U4 integrates with real U1/U2/U3/U5 only after all complete). These are addressed in U3, U4, U5 respectively.

---

### Q6: Definition of Done per Bolt (Baseline)

What criteria must every Bolt meet to count as "done"?

**Standard DoD (select all that apply):**
- [x] All Unit code complete per unit-of-work.md implementation order
- [x] Unit tests written (TDD for domain layer: U3 SchedulingUnit, U4 BookingUnit core logic)
- [x] Integration tests for inter-unit boundaries (contracts from contract-summary.md)
- [x] 80% line coverage minimum (project-wide floor)
- [x] All existing tests green (regression)
- [x] Code review passed (GitHub Flow PR to `main`)
- [x] Static analysis clean (ESLint/TypeScript or equivalent)
- [x] Contract tests against OpenAPI spec (public API)
- [x] Documentation updated (README, API docs if applicable)
- [Done]: All standard DoD items apply. TDD for domain layer (U3, U4 core), test-after for adapters. 80% line coverage project-wide. GitHub Flow PR review required to `main`.

---

### Q7: Construction Verification Command

What command should run at each Unit/batch checkpoint to verify working results? This command must be runnable on this machine.

**Proposed command** (based on monolithic TypeScript/Node.js project with Jest/Vitest):
```
npm test && npm run lint && npm run typecheck
```

**Does this command:**
- Run all test levels required (unit, integration, e2e as applicable)? [Yes/No]
- Check 80% coverage floor? [Yes/No]
- Require Docker/container runtime not installed? [Yes/No — if Yes, specify what's missing]

**If no runnable check exists yet (greenfield), you may defer selection.**

**Your verification command** (or "defer to first checkpoint"):
[Done]: defer to first checkpoint — greenfield project, tech stack not yet decided (deferred to Contract Design). Will propose concrete command once stack is chosen and project scaffolded.

---

### Q8: Construction Iteration & Execution Mode

**Current settings** (from state):
- Construction Checkpoints: enabled
- Construction Iteration: unit-major (one Unit at a time through all design stages + Code Gen)
- Unit Ownership: team (dynamic claiming from shared pool)
- Unit Gate Rhythm: per-stage (human approval at each stage checkpoint per Unit)
- Walking Skeleton: off
- Integration Branch: `main` (GitHub Flow)

**Changes needed?**
- [x] Keep current settings (unit-major, team ownership, per-stage gate rhythm, skeleton off, main branch)
- [ ] Change to **stage-major** (all Units through one design stage, then next stage) — enables swarm later
- [ ] Change to **swarm execution** (parallel AI agents) — requires stage-major
- [ ] Enable walking skeleton (skeleton stance: on)
- [ ] Change integration branch to `develop`
- [Done]: Keep current settings — unit-major, team ownership, per-stage gate rhythm, skeleton off, GitHub Flow with `main` as integration branch

---

### Q9: Team Allocation (Team Ownership, Dynamic Claiming)

**Team model**: Team ownership; Units claimed dynamically from own workspace with own AI agent; no pre-assignment; leader coordinates plan but does not take first Unit.

**Developer claiming flow:**
1. Developer claims an available Unit from the team pool (unit-major)
2. Developer works in their own workspace with their own AI agent (`aidlc-developer-agent`)
3. Developer implements Unit per Definition of Done
4. Developer opens PR to `main`
5. Reviewer reviews and approves PR (per-stage gate rhythm)
6. Reviewer merges to `main`; Unit marked complete; dependent Units become claimable

**Claimable Units by concurrency set:**
- Set 1 (immediate): U1 AuthUnit, U3 SchedulingUnit
- Set 2 (after U1): U2 RoomUnit, U5 AuditUnit
- Set 3 (after U1+U2+U3+U5): U4 BookingUnit

- [Done]: Team ownership confirmed; dynamic Unit claiming; leader coordinates but does not take first Unit; each developer uses own AI agent in own workspace; PRs to `main`

---

## Consolidated Summary Confirmation

Please confirm the consolidated answers above:

- Looks correct
- Request changes

[Answer]: Looks correct
