# Bolt Plan — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Ordered sequence of Construction Bolts for the workshop scope
> **Walking Skeleton**: U4 BookingUnit with mocked U2 RoomUnit (first Bolt)

---

## Bolt Sequence

| Bolt | Units | Walking Skeleton | Definition of Done | Confidence Hypothesis | Expected Demo |
|------|-------|------------------|-------------------|----------------------|---------------|
| **Bolt 1** | U4 BookingUnit (with mocked U2) | **Yes** — First end-to-end slice | • Booking create/cancel works with mocked rooms<br>• Availability query returns mocked data<br>• **Real Auth token validation** integrated (U1 AuthUnit)<br>• **Real SchedulingUnit** linked at build time (U3)<br>• **Simulated AuditUnit** — in-memory audit stub (real U5 in Bolt 5)<br>• DB exclusion constraint enforced<br>• 80% coverage on new code<br>• All DoD items from Q6 | "The core booking flow (check availability → book → cancel) works end-to-end with real Auth and Scheduling units, mocked Room data, and a simulated Audit stub. Overlap prevention is correct at DB level." | `GET /rooms/availability` → `POST /bookings` → `DELETE /bookings/{id}` with JWT auth |
| **Bolt 2** | U1 AuthUnit | No | • Employee & admin login working<br>• JWT access + refresh tokens issued/validated<br>• Role extraction (employee/admin)<br>• Token refresh rotation<br>• Rate limit config stored<br>• 80% coverage<br>• All DoD items | "Authentication is production-ready: tokens issue/validate correctly, roles enforce 403/401 appropriately, refresh rotation works. Security foundation solid for all later Bolts." | `POST /auth/login` (employee) → `POST /auth/login` (admin) → `POST /auth/refresh` |
| **Bolt 3** | U3 SchedulingUnit | No | • Business hours validation (configurable)<br>• Overlap detection (tsrange logic)<br>• Availability computation<br>• Adjacent booking semantics (end-exclusive)<br>• 100% unit test coverage (TDD, pure functions)<br>• Config injection works<br>• All DoD items | "Scheduling logic is mathematically correct: no overlaps possible, business hours enforced, adjacent bookings allowed. Pure functions — zero runtime surprises." | Unit test suite passing; `checkOverlap`, `computeAvailability`, `validateBusinessHours` demos |
| **Bolt 4** | U2 RoomUnit | No | • Room CRUD (admin): create, update, soft-delete<br>• Room queries (employee): list, detail<br>• Soft-delete blocks when active bookings exist<br>• Seed script (5-10 rooms)<br>• `getRooms()`, `getBookings()` for U4 integration<br>• 80% coverage<br>• All DoD items | "Room catalog is complete: admin manages rooms, employees browse. Integration with U4 BookingUnit replaces mocks — real room data flows through availability and booking." | `POST /rooms` (admin) → `GET /rooms` → `GET /rooms/{id}` → `DELETE /rooms/{id}` (soft-delete) |
| **Bolt 5** | U5 AuditUnit | No | • AuditLog entity + append-only repo<br>• `logEvent()` sync call from U4 (same TX)<br>• `GET /audit` paginated, filterable (admin only)<br>• Integration test: booking create/cancel → audit entry in same TX<br>• 80% coverage<br>• All DoD items | "Audit trail is immutable and consistent: every booking create/cancel writes an audit entry in the same transaction. Admin queries return complete history. **Replaces Bolt 1's simulated audit stub.**" | `GET /audit` (admin) shows create/cancel events with user, room, time range |

---

## Bolt Ordering Rationale

**Heuristic**: Walking skeleton first (explicitly chosen in Q1A), then risk-first for remaining Bolts.

1. **Bolt 1 (U4 Walking Skeleton)** — Highest value + highest integration risk. Proves the core user journey works end-to-end with **real Auth (U1)** and **real Scheduling (U3)**, while simulating Room (U2) and Audit (U5) to unblock early integration.
2. **Bolt 2 (U1 AuthUnit)** — Foundation for all protected endpoints. Security risk tackled early. Enables real tokens for Bolts 3-5 (already real in Bolt 1).
3. **Bolt 3 (U3 SchedulingUnit)** — Pure domain logic, highest correctness risk (overlap prevention). TDD from scratch. No runtime deps, builds fast. Already real in Bolt 1.
4. **Bolt 4 (U2 RoomUnit)** — Replaces mocks in U4. Admin CRUD + employee queries. Depends on U1 (admin auth) — Bolt 2 done.
5. **Bolt 5 (U5 AuditUnit)** — Compliance requirement. Depends on U1 (admin auth) — Bolt 2 done. Integrates with U4 (already built in Bolt 1) — replaces Bolt 1's simulated audit stub with real transactional AuditUnit.

---

## Walking Skeleton Details

**Unit**: U4 BookingUnit (with mocked U2 RoomUnit)

**Exercises end-to-end**:
1. `GET /rooms/availability` → returns mocked room availability (uses **real U3 SchedulingUnit** for calculation)
2. `POST /bookings` → creates booking (uses **real U3** for overlap check, **simulated Audit stub** for logging, **real U1** for auth)
3. `DELETE /bookings/{id}` → cancels booking (frees slot, audit logged to stub)

**Mocks/Simulations for skeleton**:
- **U2 RoomUnit**: **SIMULATED** — in-memory room array, hardcoded room details (replaces U2 calls)
- **U5 AuditUnit**: **SIMULATED** — in-memory audit stub (no DB persistence); real AuditUnit with transactional DB persistence delivered in Bolt 5

**Real integrations in Bolt 1**:
- **U1 AuthUnit**: **REAL** — JWT token validation, role extraction
- **U3 SchedulingUnit**: **REAL** — build-time linked pure functions (checkOverlap, computeAvailability, validateBusinessHours)

**Real integration in later Bolts**:
- **Bolt 4 (U2 RoomUnit)** replaces RoomUnit mocks (U4 calls real U2)
- **Bolt 2 (U1 AuthUnit)** provides real tokens (already real in Bolt 1)
- **Bolt 5 (U5 AuditUnit)** replaces simulated audit stub with real AuditUnit (DB persistence, same-TX logging)

**Skeleton checkpoint**: Human approval required after Bolt 1 verification command passes.

---

## Dependencies Between Bolts

```
Bolt 1 (U4) ──────► Bolt 2 (U1) ──────► Bolt 3 (U3)
     │                   │                   │
     │                   ▼                   │
     └──────────────► Bolt 4 (U2) ◄─────────┘
     │                   │
     ▼                   ▼
Bolt 5 (U5) ◄────────────┘
```

**Dependency details (real vs simulated in Bolt 1)**:
- Bolt 1 uses **REAL** U1 AuthUnit, **REAL** U3 SchedulingUnit (build-time link)
- Bolt 1 uses **SIMULATED** U2 RoomUnit (in-memory mock), **SIMULATED** U5 AuditUnit (in-memory stub)
- Bolt 2 (U1) must complete before Bolts 3, 4, 5 (all depend on Auth for admin operations)
- Bolt 3 (U3) is build-time linked to U4 (already real in Bolt 1)
- Bolt 4 (U2) depends on Bolt 2 (U1 for admin auth) — replaces Bolt 1's RoomUnit mock
- Bolt 5 (U5) depends on Bolt 2 (U1 for admin auth) — replaces Bolt 1's AuditUnit stub with real DB-persisted AuditUnit
- Bolt 5 integrates with Bolt 1's U4 (same-TX audit logging)

---

## Upstream Artifact References

This Bolt Plan consumes and traces to the following Inception phase artifacts:

- **Requirements** (`inception/requirements-analysis/requirements.md`) — 58 requirement IDs (FR1-FR7, NFR1-NFR4) defining functional and non-functional requirements
- **Components** (`inception/domain-design/components.md`) — 7 components (AuthComponent, RoomComponent, SchedulingKernel, BookingComponent, AvailabilityComponent, AuditComponent, ConfigComponent) with entities and interactions
- **Units of Work** (`inception/units-generation/unit-of-work.md`) — 5 Units (U1 AuthUnit, U2 RoomUnit, U3 SchedulingUnit, U4 BookingUnit, U5 AuditUnit) with responsibilities and implementation order
- **Unit Dependencies** (`inception/units-generation/unit-of-work-dependency.md`) — Dependency DAG, integration points, parallel development sets, and walking skeleton definition

Each Bolt entry above maps to Units defined in `unit-of-work.md`, which trace to User Stories (in `user-stories/stories.md`), which trace to Requirements (in `requirements-analysis/requirements.md`). The dependency ordering respects the DAG in `unit-of-work-dependency.md`.

---

## Construction Verification Command

**Deferred to first checkpoint** — Greenfield project, tech stack not yet decided (deferred to Contract Design). Will propose concrete command once stack is chosen and project scaffolded.

Examples:
- TypeScript/Node.js: `npm test && npm run lint && npm run typecheck`
- Python: `pytest && ruff check && mypy`
- Go: `go test ./... && golangci-lint run`

---

## Completion

:calendar: **Bolt Plan complete**

**Next**: Team Allocation, Risk & Sequencing Rationale, External Dependency Map