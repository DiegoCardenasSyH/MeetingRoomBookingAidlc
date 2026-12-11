# Team Allocation — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Bolt-to-mob assignment for workshop scope (22 stages, splits into Units)
> **Team Formation**: SKIPped for workshop scope — all Bolts use `aidlc-developer-agent` (AI)

---

## Mob Composition per Bolt

Since team-formation was SKIPped for workshop scope, all Bolts are planned for `aidlc-developer-agent` (AI). Each Bolt runs with a 3-role AI mob:

| Bolt | Unit(s) | Driver | Navigator | Researcher |
|------|---------|--------|-----------|------------|
| **Bolt 1** | U4 BookingUnit (Walking Skeleton) | `aidlc-developer-agent` | `aidlc-developer-agent` | `aidlc-developer-agent` |
| **Bolt 2** | U1 AuthUnit | `aidlc-developer-agent` | `aidlc-developer-agent` | `aidlc-developer-agent` |
| **Bolt 3** | U3 SchedulingUnit | `aidlc-developer-agent` | `aidlc-developer-agent` | `aidlc-developer-agent` |
| **Bolt 4** | U2 RoomUnit | `aidlc-developer-agent` | `aidlc-developer-agent` | `aidlc-developer-agent` |
| **Bolt 5** | U5 AuditUnit | `aidlc-developer-agent` | `aidlc-developer-agent` | `aidlc-developer-agent` |

---

## Role Responsibilities (AI Mob)

### Driver
- Writes code, tests, and configuration
- Implements the current task end-to-end
- Runs verification commands locally

### Navigator
- Reviews driver's changes in real-time
- Ensures alignment with architecture, contracts, and DoD
- Catches edge cases, security issues, test gaps
- Guides refactoring and design decisions

### Researcher
- Looks up library docs, API references, best practices
- Finds prior art in codebase (patterns, utilities, configs)
- Validates external dependency usage (PostgreSQL, JWT libs, etc.)
- Prepares context for next task

---

## Mob Rotation (Simulated)

For AI-only mobs, roles rotate per task within a Bolt:
- Each task (e.g., "implement login endpoint", "write overlap detection tests") gets a fresh role assignment
- The conductor (this workflow) assigns roles per task via task dispatch
- All three roles are fulfilled by `aidlc-developer-agent` invocations with different prompts

---

## Bolt-to-Bolt Handoffs

| From Bolt | To Bolt | Handoff Artifacts | Verification |
|-----------|---------|-------------------|--------------|
| Bolt 1 (U4) | Bolt 2 (U1) | AuthComponent interface (`validateToken`), token format | Bolt 1's mocked auth replaced with real U1 |
| Bolt 2 (U1) | Bolt 3 (U3) | — (U3 has no runtime deps) | U3 pure functions compile independently |
| Bolt 2 (U1) | Bolt 4 (U2) | AuthComponent interface, admin role check | U2 admin endpoints use real U1 validation |
| Bolt 2 (U1) | Bolt 5 (U5) | AuthComponent interface, admin role check | U5 admin queries use real U1 validation |
| Bolt 1 (U4) | Bolt 4 (U2) | RoomService interface (`getRooms`, `getBookings`) | U4 mocks replaced with real U2 calls |
| Bolt 1 (U4) | Bolt 5 (U5) | AuditService interface (`logEvent`) | U4 audit calls use real U5 (already integrated in Bolt 1) |

---

## Parallel Development Note

**Serial execution chosen** (Q3A) — one Bolt at a time, fully verified before next starts. This is the safest approach for workshop scope and aligns with `Construction Execution: serial` default.

If parallel execution were enabled later, the DAG allows:
- **Set 1**: U1 AuthUnit + U3 SchedulingUnit (no dependencies)
- **Set 2**: U2 RoomUnit (after U1)
- **Set 3**: U5 AuditUnit (after U1)
- **Set 4**: U4 BookingUnit (after U1, U2, U3, U5)

But per Q8, we keep defaults: `unit-major`, `serial`, `checkpoints enabled`.

---

## Escalation Path

For AI-only construction, escalation is to the **human conductor** (you):
1. **Blocked on decision** → Conductor answers or runs `aidlc engine orchestrate next` with guidance
2. **Test failure / verification fail** → Conductor reviews, guides fix or requests changes
3. **Architecture deviation** → Conductor invokes `aidlc-architecture-reviewer-agent` for review
4. **Security concern** → Conductor invokes `aidlc-devsecops-agent` for threat model review

---

## Completion

:calendar: **Team Allocation complete**

All 5 Bolts assigned to `aidlc-developer-agent` mobs (driver/navigator/researcher). Serial execution with checkpoint verification between Bolts.