# Team Allocation — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Team Model**: Several teams/people — each developer owns a Unit, assisted by their code agent. Serial execution.

---

## Program Board (Bolt → Developer Assignment)

Each Bolt is owned by a human developer, assisted by their AI code agent (`aidlc-developer-agent`). The developer acts as the **driver**; the AI agent acts as **navigator/researcher** pair. A separate **integration lead** reviews and merges PRs.

| Bolt | Primary Unit | Developer (Owner) | AI Agent Assistant | Integration Lead (PR Review/Approve) |
|------|--------------|-------------------|---------------------|--------------------------------------|
| **Bolt 1** | U4 BookingUnit (walking skeleton, mocked U2, U1, U5) | **[TBD: Developer Name]** | `aidlc-developer-agent` | **[TBD: Integration Lead Name]** |
| **Bolt 2** | U1 AuthUnit | **[TBD: Developer Name]** | `aidlc-developer-agent` | **[TBD: Integration Lead Name]** |
| **Bolt 3** | U2 RoomUnit | **[TBD: Developer Name]** | `aidlc-developer-agent` | **[TBD: Integration Lead Name]** |
| **Bolt 4** | U3 SchedulingUnit (library) | **[TBD: Developer Name]** | `aidlc-developer-agent` | **[TBD: Integration Lead Name]** |
| **Bolt 5** | U5 AuditUnit | **[TBD: Developer Name]** | `aidlc-developer-agent` | **[TBD: Integration Lead Name]** |

> **Note**: Developer names and integration lead to be filled in before Construction starts. Each developer works in their own environment (branch/worktree) and opens PRs for review.

---

## Roles & Responsibilities

### Developer (Owner) — Driver
- Owns the Unit end-to-end: design, implementation, tests, documentation
- Writes code, makes design decisions, runs local verification
- Opens PR when Definition of Done is met locally
- Responds to review feedback, iterates until approved

### AI Agent Assistant (`aidlc-developer-agent`) — Navigator / Researcher
- **Navigator**: Reviews code in real-time, suggests improvements, catches edge cases, ensures alignment with contracts/architecture
- **Researcher**: Investigates library options, DB syntax, security patterns, performance considerations
- **Pair programming**: Works interactively with the developer in their IDE/terminal
- Does **not** own the code — developer is the responsible party

### Integration Lead — PR Review & Merge
- Reviews PRs for: correctness, contract compliance, test coverage, security, maintainability
- Runs integration verification (pulls branch, runs full test suite)
- Approves and merges to `develop` (integration branch)
- Coordinates mock replacement across Bolts (e.g., Bolt 1 → Bolt 2/3/5 transitions)
- **One integration lead for all Bolts** (or rotating, but consistent)

---

## Per-Bolt Developer Focus

### Bolt 1: Walking Skeleton — U4 BookingUnit
**Developer**: **[TBD]**

**Objective**: Deliver end-to-end booking flow with mocked dependencies

| Focus Area | Developer Owns | AI Agent Assists With |
|------------|----------------|----------------------|
| Booking endpoints (availability, create, cancel, list, detail) | ✅ | Code gen, test scaffolding |
| SchedulingKernel integration (build-time link) | ✅ | Overlap logic review, TDD for U3 functions |
| Mocked RoomUnit (in-memory room data) | ✅ | Mock design, contract alignment |
| Mocked AuthUnit (test header middleware) | ✅ | Middleware pattern, test scenarios |
| Mocked AuditUnit (in-memory audit store) | ✅ | Transaction boundary simulation |
| Idempotency key enforcement | ✅ | DB constraint design, collision tests |
| Config endpoints (business hours, rate limit) | ✅ | ConfigComponent integration |
| **Integration tests**: full flow (availability → book → cancel) | ✅ | Test orchestration, edge case generation |

**Mock Replacement Coordination**: Developer documents mock interfaces clearly so Bolt 2/3/5 developers can replace them seamlessly.

---

### Bolt 2: U1 AuthUnit
**Developer**: **[TBD]**

**Objective**: Solid authentication foundation; replaces Bolt 1's mocked auth

| Focus Area | Developer Owns | AI Agent Assists With |
|------------|----------------|----------------------|
| `POST /auth/login` — JWT access + refresh tokens | ✅ | JWT library selection, token structure |
| `POST /auth/refresh` — token rotation | ✅ | Rotation logic, security review |
| `AuthComponent.validateToken(token)` middleware | ✅ | Middleware pattern, error handling |
| Role extraction & enforcement (admin 403) | ✅ | RBAC patterns, test cases |
| Rate limit config (ConfigComponent) | ✅ | Config integration |
| Dev signing keys / secrets manager integration | ✅ | Key management patterns |
| **Integration test**: Replace Bolt 1's test header with real JWT on all U4 endpoints | ✅ | Migration test design |

**Handoff to Bolt 1**: Provides real `AuthComponent` that Bolt 1's mocked middleware is swapped for. Coordinates with integration lead.

---

### Bolt 3: U2 RoomUnit
**Developer**: **[TBD]**

**Objective**: Room catalog management; replaces Bolt 1's mocked RoomUnit

| Focus Area | Developer Owns | AI Agent Assists With |
|------------|----------------|----------------------|
| Room entity + repository | ✅ | ORM mapping, migration |
| Admin CRUD: create, read, update, soft-delete | ✅ | REST patterns, validation |
| Employee queries: list, detail | ✅ | Query optimization |
| Soft-delete blocked by active bookings | ✅ | Conflict detection logic |
| Seed script (5-10 rooms at deploy) | ✅ | Idempotent seed design |
| `RoomComponent.getRooms()` for U4 | ✅ | Contract compliance |
| `RoomComponent.getBookings(roomId, start, end)` for U4 | ✅ | Overlap data shape |
| **Integration test**: Replace Bolt 1's in-memory room data with real U2 calls in U4 | ✅ | Migration test design |

**Depends On**: Bolt 2 (U1 AuthUnit for admin token validation)

---

### Bolt 4: U3 SchedulingUnit (Library)
**Developer**: **[TBD]**

**Objective**: Pure scheduling logic with 100% TDD coverage

| Focus Area | Developer Owns | AI Agent Assists With |
|------------|----------------|----------------------|
| `validateBusinessHours(start, end, config)` | ✅ | Timezone handling, holiday calendar |
| `checkOverlap(roomId, start, end, existingBookings)` | ✅ | tsrange intersection logic, edge cases |
| `computeAvailability(roomIds, start, end, existingBookings)` | ✅ | Free/busy algorithm, performance |
| Adjacent booking semantics (end-exclusive) | ✅ | Boundary test generation |
| Pure functions — no side effects, no DB, no external deps | ✅ | Architecture enforcement |
| **100% unit test coverage (TDD — test-first)** | ✅ | Test case generation, mutation testing |
| Semantic versioning (`SchedulingKernelV1`, `V2`, ...) | ✅ | Versioning strategy |

**Consumed By**: Bolt 1 (U4) at build time — library linked during U4 compilation.

---

### Bolt 5: U5 AuditUnit
**Developer**: **[TBD]**

**Objective**: Immutable audit trail with transactional consistency; replaces Bolt 1's mocked audit

| Focus Area | Developer Owns | AI Agent Assists With |
|------------|----------------|----------------------|
| `AuditLog` entity + append-only repository | ✅ | Schema design, immutability enforcement |
| `AuditComponent.logEvent(event)` — sync call from U4 in same TX | ✅ | Transaction boundary, error handling |
| `GET /audit` — paginated, filterable (admin only) | ✅ | Query performance, filter design |
| Event types: `BookingCreated` (idempotencyKey), `BookingCancelled` (cancelledBy, reason) | ✅ | Event schema, correlation |
| **Integration test**: Replace Bolt 1's in-memory audit store with real U5 (DB transaction) | ✅ | Migration test design |

**Depends On**: Bolt 2 (U1 AuthUnit for admin token validation)

---

## Execution Model: Serial, Unit-Major, Checkpoints Enabled

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Construction Iteration** | `unit-major` | One Unit at a time through all design stages + Code Gen |
| **Construction Execution** | `serial` | One Bolt at a time; each verified before next starts |
| **Checkpoints** | `enabled` | Human approval at each Bolt completion |
| **Branching** | Feature branches from `develop` | Per project.md: GitFlow-like, `develop` is integration branch |
| **Merge** | PR → `develop` after integration lead approval | GitHub Flow with mandatory review |

### Workflow Per Bolt

1. **Developer** checks out feature branch from `develop` (e.g., `feat/bolt-1-booking-skeleton`)
2. **Developer + AI Agent** implement Unit per Definition of Done
3. **Developer** runs local verification (`npm test && npm run lint && npm run typecheck` — or equivalent for chosen stack)
4. **Developer** opens PR to `develop`
5. **Integration Lead** reviews PR (code + runs integration verification)
6. **Integration Lead** approves & merges to `develop`
7. **Checkpoint**: Bolt marked complete; next Bolt starts

---

## Mock Replacement Coordination

| Mock (Bolt 1) | Replaced In | By Developer | Coordination |
|---------------|-------------|--------------|--------------|
| U2 RoomUnit (in-memory room data) | Bolt 3 | **[TBD: Bolt 3 Developer]** | Bolt 1 developer documents `RoomComponent` interface; Bolt 3 implements it |
| U1 AuthUnit (test header middleware) | Bolt 2 | **[TBD: Bolt 2 Developer]** | Bolt 1 developer documents middleware signature; Bolt 2 implements real JWT validation |
| U5 AuditUnit (in-memory audit store) | Bolt 5 | **[TBD: Bolt 5 Developer]** | Bolt 1 developer documents `AuditComponent.logEvent` interface; Bolt 5 implements real DB transaction |

**Integration Lead** oversees all three replacements and verifies no regressions in Bolt 1's functionality after each replacement.

---

## If Team Formation Runs Later

If formal Team Formation (stage 1.5) is run for a future increment, the structure would map to Team Topologies:

| Team Type | Composition | Interaction Mode | Bolts |
|-----------|-------------|------------------|-------|
| **Stream-Aligned** | 5-9 people (dev, test, ops, UX) | Owns full lifecycle | All |
| **Enabling** | Coaches for TDD, security, observability | Time-boxed engagement | Bolt 2 (security), Bolt 4 (TDD) |
| **Platform** | Provides DB, auth, CI/CD as services | X-as-a-Service | All (infra dependencies) |

Until then, the **Several teams/people** model applies: one developer per Unit, one integration lead, AI agent assistance throughout.