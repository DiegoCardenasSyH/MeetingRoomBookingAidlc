# Team Allocation — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Bolt-to-mob assignment for workshop scope (22 stages, splits into Units)
> **Team Formation**: Several teams/people — each developer takes their Unit from their own environment, assisted by their code agent
> **Construction Execution**: Serial (one Bolt at a time, fully verified before next starts)

---

## Unit Ownership & Integration Responsibility

| Unit | Responsible Developer | Code Agent | Integration PR Reviewer |
|------|----------------------|------------|-------------------------|
| **U1 AuthUnit** | *[Por definir]* | `aidlc-developer-agent` | *[Por definir]* |
| **U2 RoomUnit** | *[Por definir]* | `aidlc-developer-agent` | *[Por definir]* |
| **U3 SchedulingUnit** | *[Por definir]* | `aidlc-developer-agent` | *[Por definir]* |
| **U4 BookingUnit** | *[Por definir]* | `aidlc-developer-agent` | *[Por definir]* |
| **U5 AuditUnit** | *[Por definir]* | `aidlc-developer-agent` | *[Por definir]* |

**Integration PR Reviewer** — Responsible for reviewing and merging PRs that cross Unit boundaries (e.g., U4 calling U2, U1, U5). This role can be shared or assigned to one person per integration boundary.

---

## Mob Composition per Bolt (Serial Execution)

Each Bolt runs with a mob of human developers + their code agents. Roles rotate per task.

| Bolt | Unit(s) | Driver | Navigator | Researcher | Code Agent |
|------|---------|--------|-----------|------------|------------|
| **Bolt 1** | U4 BookingUnit (Walking Skeleton) | *[Por definir]* | *[Por definir]* | *[Por definir]* | `aidlc-developer-agent` |
| **Bolt 2** | U1 AuthUnit | *[Por definir]* | *[Por definir]* | *[Por definir]* | `aidlc-developer-agent` |
| **Bolt 3** | U3 SchedulingUnit | *[Por definir]* | *[Por definir]* | *[Por definir]* | `aidlc-developer-agent` |
| **Bolt 4** | U2 RoomUnit | *[Por definir]* | *[Por definir]* | *[Por definir]* | `aidlc-developer-agent` |
| **Bolt 5** | U5 AuditUnit | *[Por definir]* | *[Por definir]* | *[Por definir]* | `aidlc-developer-agent` |

---

## Role Responsibilities (Human + Code Agent)

### Driver
- Writes code, tests, and configuration using their code agent
- Implements the current task end-to-end
- Runs verification commands locally

### Navigator
- Reviews driver's changes in real-time (including code agent output)
- Ensures alignment with architecture, contracts, and DoD
- Catches edge cases, security issues, test gaps
- Guides refactoring and design decisions

### Researcher
- Looks up library docs, API references, best practices
- Finds prior art in codebase (patterns, utilities, configs)
- Validates external dependency usage (PostgreSQL, JWT libs, etc.)
- Prepares context for next task

### Code Agent (`aidlc-developer-agent`)
- Assists driver with code generation, test writing, refactoring
- Runs verification commands
- Enforces static analysis, formatting, type-checking

---

## Bolt-to-Bolt Handoffs

| From Bolt | To Bolt | Handoff Artifacts | Verification |
|-----------|---------|-------------------|--------------|
| Bolt 1 (U4) | Bolt 2 (U1) | AuthComponent interface (`validateToken`), token format | Bolt 1's **simulated auth** replaced with real U1 |
| Bolt 2 (U1) | Bolt 3 (U3) | — (U3 has no runtime deps) | U3 pure functions compile independently |
| Bolt 2 (U1) | Bolt 4 (U2) | AuthComponent interface, admin role check | U2 admin endpoints use real U1 validation |
| Bolt 2 (U1) | Bolt 5 (U5) | AuthComponent interface, admin role check | U5 admin queries use real U1 validation |
| Bolt 1 (U4) | Bolt 4 (U2) | RoomService interface (`getRooms`, `getBookings`) | Bolt 1's **simulated RoomUnit** replaced with real U2 calls |
| Bolt 1 (U4) | Bolt 5 (U5) | AuditService interface (`logEvent`) | Bolt 1's **simulated AuditUnit** replaced with real U5 (integrated in Bolt 5) |

---

## Walking Skeleton (Bolt 1) — Real vs Simulated Dependencies

| Dependency | In Bolt 1 (Walking Skeleton) | Replaced in Bolt | Notes |
|------------|------------------------------|------------------|-------|
| **U1 AuthUnit** | **REAL** — real JWT validation, token format | — | Real integration from start |
| **U3 SchedulingUnit** | **REAL** — pure functions linked at build time | — | No runtime dependency |
| **U5 AuditUnit** | **SIMULATED** — in-memory audit log (no persistence) | **Bolt 5** | Real AuditUnit with DB persistence delivered in Bolt 5 |
| **U2 RoomUnit** | **SIMULATED** — in-memory room array, hardcoded room details | **Bolt 4** | Real RoomUnit with DB, CRUD, and queries delivered in Bolt 4 |

**Key clarification**: Bolt 1 uses real Auth (U1) and Scheduling (U3), but simulates Room (U2) and Audit (U5). The simulated Audit in Bolt 1 is a lightweight in-memory stub sufficient for the skeleton demo; the full AuditUnit with transactional DB persistence is built in Bolt 5 and replaces the stub.

---

## Parallel Development Note

**Serial execution maintained** — one Bolt at a time, fully verified before next starts. This is the safest approach for workshop scope.

If parallel execution were enabled later, the DAG allows:
- **Set 1**: U1 AuthUnit + U3 SchedulingUnit (no dependencies)
- **Set 2**: U2 RoomUnit (after U1)
- **Set 3**: U5 AuditUnit (after U1)
- **Set 4**: U4 BookingUnit (after U1, U2, U3, U5)

---

## Escalation Path

For human + code agent construction, escalation is to the **human conductor** (you):
1. **Blocked on decision** → Conductor answers or runs `aidlc engine orchestrate next` with guidance
2. **Test failure / verification fail** → Conductor reviews, guides fix or requests changes
3. **Architecture deviation** → Conductor invokes `aidlc-architecture-reviewer-agent` for review
4. **Security concern** → Conductor invokes `aidlc-devsecops-agent` for threat model review

---

## Completion

:calendar: **Team Allocation complete**

All 5 Units assigned to human developers assisted by `aidlc-developer-agent`. Serial execution with checkpoint verification between Bolts. Walking skeleton (Bolt 1) uses real Auth and Scheduling, simulates Room and Audit. Simulations replaced in Bolts 4 and 5 respectively.