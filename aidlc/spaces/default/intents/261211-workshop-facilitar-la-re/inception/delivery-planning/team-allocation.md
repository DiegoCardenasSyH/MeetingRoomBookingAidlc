# Team Allocation — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Team Model**: Multiple independent developers; team ownership; Units claimed dynamically from own workspace with own AI agent; no pre-assignment; leader coordinates plan but does not take first Unit.
> **Integration Branch**: `main` (GitHub Flow — feature branches from `main`, merge via Pull Request)

---

## Team Model: Team Ownership, Dynamic Unit Claiming

Unit ownership is **team**. Units sit in a claimable pool. Any developer takes an available Unit from their own workspace using their own AI agent. There is **no pre-assignment** of developers to Units or Bolts. The leader coordinates the plan and the Bolt sequence but does not automatically take the first Unit.

**Concurrency**: Units with no pending dependencies (U1 AuthUnit, U3 SchedulingUnit) can be developed concurrently by independent developers. Dependent Units (U2, U5 after U1; U4 after U1+U2+U3+U5) become claimable once their dependencies are complete.

---

## Unit → Bolt Mapping (One Bolt per Unit)

| Bolt | Unit | Kind | Depends On | Claimable When | Primary AI Agent |
|------|------|------|------------|----------------|------------------|
| **Bolt U1** | U1 AuthUnit | `service` | — | Immediately | `aidlc-developer-agent` (developer's own agent) |
| **Bolt U3** | U3 SchedulingUnit | `library` | — (build-time to U4) | Immediately | `aidlc-developer-agent` (developer's own agent) |
| **Bolt U2** | U2 RoomUnit | `service` | U1 AuthUnit | After U1 complete | `aidlc-developer-agent` (developer's own agent) |
| **Bolt U5** | U5 AuditUnit | `service` | U1 AuthUnit | After U1 complete | `aidlc-developer-agent` (developer's own agent) |
| **Bolt U4** | U4 BookingUnit | `service` | U1, U2, U3, U5 | After all deps complete | `aidlc-developer-agent` (developer's own agent) |

> **Note**: No developer names are pre-assigned. Developers claim Units dynamically as they become available. Each developer works in their own workspace with their own AI agent and opens PRs to `main` for review.

---

## Roles & Responsibilities

### Developer (Unit Claimant) — Driver
- Claims an available Unit from the team pool (unit-major)
- Works in their own workspace with their own AI agent
- Owns the Unit end-to-end: design, implementation, tests, documentation
- Writes code, makes design decisions, runs local verification
- Opens PR to `main` when Definition of Done is met locally
- Responds to review feedback, iterates until approved

### AI Agent (`aidlc-developer-agent`) — Navigator / Researcher
- **Navigator**: Reviews code in real-time, suggests improvements, catches edge cases, ensures alignment with contracts/architecture
- **Researcher**: Investigates library options, DB syntax, security patterns, performance considerations
- **Pair programming**: Works interactively with the developer in their IDE/terminal
- Does **not** own the code — the developer is the responsible party

### Leader — Plan Coordination
- Coordinates the Bolt plan and Unit sequence
- Does **not** automatically take the first Unit — Units are claimed dynamically by developers
- Tracks which Units are claimable, claimed, and blocked by dependencies
- Coordinates dependency transitions (e.g., U2/U5 become claimable after U1; U4 becomes claimable after U1+U2+U3+U5)
- Ensures per-stage gate rhythm is honored (human approval at each Unit stage checkpoint)

### Reviewer — PR Review & Merge
- Reviews PRs for: correctness, contract compliance, test coverage, security, maintainability
- Runs integration verification (pulls branch, runs full test suite)
- Approves and merges to `main` (integration branch)
- Maintains per-stage gate rhythm

---

## Execution Model: Unit-Major, Per-Stage Gate Rhythm, Main Branch

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Construction Iteration** | `unit-major` | One Unit at a time through all design stages + Code Generation |
| **Unit Ownership** | `team` | Units claimed dynamically from shared pool; no pre-assignment |
| **Unit Gate Rhythm** | `per-stage` | Human approval at each stage checkpoint per Unit |
| **Walking Skeleton** | `off` | No gated skeleton; independent Units develop without blocking |
| **Integration Branch** | `main` | GitHub Flow — feature branches from `main`, merge via PR |
| **Merge** | PR → `main` after review | Main is always deployable |

### Workflow Per Unit

1. **Developer** claims an available Unit from the team pool (unit-major, team ownership)
2. **Developer** works in their own workspace with their own AI agent
3. **Developer** implements Unit per Definition of Done
4. **Developer** runs local verification (verification command per checkpoint)
5. **Developer** opens PR to `main`
6. **Reviewer** reviews PR (per-stage gate rhythm)
7. **Reviewer** approves & merges to `main`
8. **Checkpoint**: Unit marked complete; dependent Units become claimable

---

## Per-Unit Focus

### Bolt U1: AuthUnit (`u1-auth`)
- **Claimable**: Immediately (Set 1)
- **Focus**: JWT issuance/validation/refresh, role extraction, admin protection
- **Blocks**: U2 (admin auth), U4 (token validation), U5 (admin auth)

### Bolt U3: SchedulingUnit (`u3-scheduling`)
- **Claimable**: Immediately (Set 1)
- **Focus**: Pure scheduling logic — business hours, overlap detection, availability computation
- **Blocks**: U4 (build-time link)

### Bolt U2: RoomUnit (`u2-room`)
- **Claimable**: After U1 complete (Set 2)
- **Focus**: Room CRUD (admin), queries (employee), soft-delete, `getRooms()`/`getBookings()` for U4
- **Depends On**: U1
- **Blocks**: U4

### Bolt U5: AuditUnit (`u5-audit`)
- **Claimable**: After U1 complete (Set 2)
- **Focus**: AuditLog entity, `logEvent()` in same TX as booking, `GET /audit` admin query
- **Depends On**: U1
- **Blocks**: U4

### Bolt U4: BookingUnit (`u4-booking`)
- **Claimable**: After U1 + U2 + U3 + U5 complete (Set 3)
- **Focus**: Booking create/cancel/list/detail, availability query, config endpoints
- **Depends On**: U1, U2, U3, U5
- **Blocks**: none (final Unit)

---

## If Team Formation Runs Later

If formal Team Formation (stage 1.5) is run for a future increment, the structure would map to Team Topologies:

| Team Type | Composition | Interaction Mode | Units |
|-----------|-------------|------------------|-------|
| **Stream-Aligned** | 5-9 people (dev, test, ops, UX) | Owns full lifecycle | All |
| **Enabling** | Coaches for TDD, security, observability | Time-boxed engagement | U2 (security), U4 (TDD domain logic) |
| **Platform** | Provides DB, auth, CI/CD as services | X-as-a-Service | All (infra dependencies) |

Until then, the **team ownership, dynamic claiming** model applies: one developer per Unit claimed from the pool, leader coordinates but does not take first Unit.
