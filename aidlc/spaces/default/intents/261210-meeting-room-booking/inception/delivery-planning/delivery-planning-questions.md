# Delivery Planning Questions — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Plan Bolt sequence, team allocation, risk rationale, and external dependencies
> **Inputs**: Requirements, User Stories (21), Mockups, Components, Units (5), Contract Summary, Team Practices

---

## Context Summary

**Units (5)**: AuthUnit (U1), RoomUnit (U2), SchedulingUnit (U3), BookingUnit (U4), AuditUnit (U5)
**Deployment**: Monolithic — all units compile to single artifact
**Walking Skeleton**: U4 BookingUnit (with mocked U2 RoomUnit) — exercises: availability query → create booking → cancel booking
**Scope**: Workshop (22 stages, splits into Units)
**Team Practices**: GitHub Flow, TDD for domain layer, 80% coverage, staging on merge / production manual approval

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
- U4 (BookingUnit): Depends on U1, U2, U3, U5 — **Walking Skeleton Unit**
- U5 (AuditUnit): Depends on U1 (admin auth)

**Parallel Development Sets**:
- Set 1: U1 AuthUnit, U3 SchedulingUnit (no dependencies)
- Set 2: U2 RoomUnit (after U1)
- Set 3: U5 AuditUnit (after U1)
- Set 4: U4 BookingUnit (after U1, U2, U3, U5)

---

## Questions

### Q1: Bolt Sequencing Strategy

How should we order the Bolts through the DAG? Each Bolt is one Construction pass over one or more Units.

**A. Primary sequencing heuristic:**
- [x] **Walking skeleton first** — U4 BookingUnit (with mocks) as Bolt 1; proves end-to-end integration; then U2, U5, U1 polish
- [ ] **Risk-first (WSJF)** — Score each Unit by (value + urgency + risk-reduction) / size; highest score first
- [ ] **Value-first** — Ship highest user-value Units first (U4 BookingUnit core flow)
- [ ] **Foundation-first** — U1 → U2 → U3 → U5 → U4 (topological order, safer but delays user value)
- [ ] **Hybrid** — Walking skeleton first, then risk-first for remaining
- [Answer]: Walking skeleton first (A)

**B. Bolt granularity:**
- [ ] **One Unit per Bolt** — U1, U2, U3, U4, U5 as separate Bolts (finest granularity, most checkpoints)
- [ ] **Bundle related Units** — e.g., U1+U3 (foundational), U2 (rooms), U4 (core), U5 (audit)
- [x] **Walking skeleton as Bolt 1 (U4 with mocks)**, then one Unit per Bolt
- [ ] **Custom** — describe in answer
- [Answer]: Walking skeleton as Bolt 1 (U4 with mocks), then one Unit per Bolt (C)

**C. Walking Skeleton confirmation (if scope-dependent and skeleton: on):**
The team practices affirm scope-dependent walking skeleton for feature scope. First Unit U4 BookingUnit (with mocked U2) exercises: availability → book → cancel.
- Is this the correct walking skeleton for this project?
- [Answer]: Yes, U4 BookingUnit with mocked U2 RoomUnit is the correct walking skeleton. It exercises the core booking flow: check availability → create booking → cancel booking.

---

### Q2: Scoring Model (if WSJF or formal model chosen)

If you selected a formal scoring model in Q1A, define the weights:

| Factor | Weight (0-100) | Notes |
|--------|----------------|-------|
| User-Business Value | [Answer]: N/A (Walking skeleton first chosen, not WSJF) | Revenue, user satisfaction, strategic importance |
| Time Criticality | [Answer]: N/A | Deadlines, regulatory dates, market windows |
| Risk Reduction | [Answer]: N/A | Technical uncertainty, architectural validation |
| Job Size (divisor) | [Answer]: N/A | Effort estimate (story points, ideal days) |

**WSJF Score** = (Value + Urgency + Risk-Reduction) / Size

[Answer]: Not applicable — Walking skeleton first sequencing chosen in Q1A. Risk-first ordering applied implicitly for post-skeleton Bolts (U1, U3, U2, U5).

---

### Q3: Parallel Bolt Execution

Can multiple Bolts run concurrently, or must they be serial?

**A. Execution model:**
- [x] **Serial (one Bolt at a time)** — each Bolt fully verified before next starts (safest for workshop)
- [ ] **Parallel where DAG allows** — Set 1 (U1+U3) and Set 2 (U2) and Set 3 (U5) can run concurrently after U1
- [ ] **Swarm mode** — AI agents build in parallel with human oversight (requires `Construction Execution: swarm`)
- [Answer]: Serial execution for workshop scope. Each Bolt verified before next starts.

**B. If parallel: mob composition per Bolt:**
Describe which Units build together and by whom (when team-formation SKIP, plan aidlc-developer-agent for all):
- [Answer]: Not applicable — serial execution chosen. All Bolts use `aidlc-developer-agent` (AI) since team-formation was SKIPped for workshop scope.

---

### Q4: External Dependencies & Gated Items

Are there any external blockers (APIs, data, approvals, other teams) that could delay Bolts?

| Dependency | Owner | ETA / Lead Time | Blocks Bolt(s) | Mitigation if Slips |
|------------|-------|-----------------|----------------|---------------------|
| PostgreSQL database provisioning | Infra/Platform team | 1-2 days (staging), 3-5 days (prod) | All Bolts (U1-U5 require DB) | Use local/testcontainer DB for development; mock DB for early unit tests |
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
- [x] **Walking skeleton integration** (mock-to-real transition for U2) — integration risk
- [ ] **Audit immutability + compliance** — regulatory risk
- [ ] **Other** — describe
- [Answer]: Top 3 risks: 1) Overlap prevention correctness (SchedulingUnit + DB constraint), 2) Idempotency + transaction integrity (BookingUnit create + audit in same TX), 3) Walking skeleton integration (mock-to-real U2 transition). These are tackled in Bolt 1 (U4 walking skeleton) and Bolt 2 (U1 AuthUnit + U3 SchedulingUnit).

---

### Q6: Definition of Done per Bolt (Baseline)

What criteria must every Bolt meet to count as "done"?

**Standard DoD (select all that apply):**
- [x] All Unit code complete per unit-of-work.md implementation order
- [x] Unit tests written (TDD for domain layer: U3 SchedulingUnit, U4 BookingUnit core logic)
- [x] Integration tests for inter-unit boundaries (contracts from contract-summary.md)
- [x] 80% line coverage minimum (project-wide floor)
- [x] All existing tests green (regression)
- [x] Code review passed (GitHub Flow PR)
- [x] Static analysis clean (ESLint/TypeScript or equivalent)
- [x] Contract tests against OpenAPI spec (public API)
- [x] Documentation updated (README, API docs if applicable)
- [Answer]: All standard DoD items apply. TDD for domain layer (U3, U4 core), test-after for adapters. 80% line coverage project-wide. GitHub Flow PR review required.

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
[Answer]: defer to first checkpoint — greenfield project, tech stack not yet decided (deferred to Contract Design). Will propose concrete command (e.g., `npm test && npm run lint && npm run typecheck` for TypeScript/Node, or `pytest && ruff check && mypy` for Python) once stack is chosen and project scaffolded.

---

### Q8: Construction Iteration & Execution Mode

**Current defaults** (from workflow initialization):
- Construction Checkpoints: enabled
- Construction Iteration: unit-major (one Unit at a time through all design stages + Code Gen)
- Construction Execution: serial (one Bolt at a time)

**Changes needed?**
- [x] Keep defaults (unit-major, serial, checkpoints enabled)
- [ ] Change to **stage-major** (all Units through one design stage, then next stage) — enables swarm later
- [ ] Change to **swarm execution** (parallel AI agents) — requires stage-major
- [ ] Disable checkpoints (autonomous construction)
- [Answer]: Keep defaults — unit-major, serial, checkpoints enabled. Walking skeleton (U4) completes first as integrated slice before later Units.

---

### Q9: Team Allocation (when team-formation SKIP)

Since team-formation was SKIPped for workshop scope, all Bolts plan `aidlc-developer-agent` (AI).

**Mob roles per Bolt** (driver, navigator, researcher — all AI):
- Bolt 1 (Walking Skeleton U4): driver=aidlc-developer-agent, navigator=aidlc-developer-agent, researcher=aidlc-developer-agent
- Bolt 2 (U1 AuthUnit): driver=aidlc-developer-agent, navigator=aidlc-developer-agent, researcher=aidlc-developer-agent
- Bolt 3 (U2 RoomUnit): driver=aidlc-developer-agent, navigator=aidlc-developer-agent, researcher=aidlc-developer-agent
- Bolt 4 (U3 SchedulingUnit): driver=aidlc-developer-agent, navigator=aidlc-developer-agent, researcher=aidlc-developer-agent
- Bolt 5 (U5 AuditUnit): driver=aidlc-developer-agent, navigator=aidlc-developer-agent, researcher=aidlc-developer-agent

---

## Instructions for Answering

**Answering the way you chose earlier**: I'll edit the file. Say if you'd rather be guided through them here or chat.

Please fill in your answers by replacing `[Answer]:` with your response. Use the format:
```
[Answer]: Your response here
```

For multiple choice questions, you can write the letter(s) or the full text. For open questions, provide your decision.