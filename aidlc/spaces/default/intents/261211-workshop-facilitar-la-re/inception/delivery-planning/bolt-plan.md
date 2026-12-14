# Bolt Plan — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Sequencing**: Concurrent development of independent Units; unit-major iteration
> **Execution**: Unit-major, per-stage gate rhythm, checkpoints enabled
> **Integration Branch**: `main` (GitHub Flow — feature branches from `main`, merge via Pull Request)

---

## Unit Bolt Sequence (Concurrent, Unit-Major)

Each Unit is its own Bolt — one Construction pass per Unit through all applicable design stages and Code Generation. Units with no pending dependencies can be developed concurrently by independent developers claiming them dynamically. There is **no walking skeleton** (skeleton stance: off) and no pre-assignment of developers to Units.

| Bolt | Unit | Kind | Depends On | Can Start When | Definition of Done (Baseline) | Confidence Hypothesis |
|------|------|------|------------|----------------|-------------------------------|----------------------|
| **Bolt U1** | U1 AuthUnit | `service` | — (none) | Immediately | AuthComponent: login, refresh, validateToken; role extraction; 80% coverage; all tests green | "Authentication foundation is solid: JWT issue/validate/refresh works, roles extracted, admin endpoints protected." |
| **Bolt U3** | U3 SchedulingUnit | `library` | — (none; build-time link to U4) | Immediately | Pure scheduling functions: business hours, overlap detection, availability computation; 100% TDD coverage; all tests green | "Pure scheduling logic is correct: overlap matches DB constraint, business hours configurable, availability computes correctly." |
| **Bolt U2** | U2 RoomUnit | `service` | U1 AuthUnit (admin token validation) | U1 complete | Room CRUD (admin), queries (employee), soft-delete with conflict check, seed script, `getRooms()`/`getBookings()` for U4; 80% coverage; all tests green | "Room catalog fully manageable by admins, queryable by employees; soft-delete protects booking integrity." |
| **Bolt U5** | U5 AuditUnit | `service` | U1 AuthUnit (admin token validation) | U1 complete | AuditLog entity + append-only repo, `logEvent()` in same TX as booking, `GET /audit` paginated admin query; 80% coverage; all tests green | "Audit trail immutable, transactionally consistent with bookings, admin-queryable." |
| **Bolt U4** | U4 BookingUnit | `service` | U1, U2, U3 (build-time), U5 | U1 + U2 + U3 + U5 complete | Booking create/cancel/list/detail with overlap check + idempotency + audit; availability query; config endpoints; 80% coverage; all tests green | "Core booking flow works end-to-end: availability → book → cancel, overlap rejected (409), cancelled slot immediately available." |

---

## Concurrency Sets

Units with no dependency between them can be developed concurrently by independent developers in their own workspaces:

| Concurrency Set | Units | Start Condition | Developers |
|-----------------|-------|-----------------|------------|
| **Set 1** | U1 AuthUnit, U3 SchedulingUnit | Immediately (no dependencies) | Any available developer claims dynamically |
| **Set 2** | U2 RoomUnit, U5 AuditUnit | After U1 complete | Any available developer claims dynamically |
| **Set 3** | U4 BookingUnit | After U1 + U2 + U3 + U5 complete | Any available developer claims dynamically |

**No developer pre-assignment**: Unit ownership is `team`. Units sit in a claimable pool; any developer takes a Unit from their own workspace using their own AI agent. The leader coordinates the plan and the Bolt sequence but does not automatically take the first Unit.

---

## Bolt Dependency Flow

```
Concurrent Set 1 (start immediately):
  U1 AuthUnit ───┐
  U3 SchedulingUnit ─┤
                     ├──► Concurrent Set 2 (after U1):
  U1 AuthUnit ───┘   U2 RoomUnit ───┐
                                   ├──► Concurrent Set 3 (after U1+U2+U3+U5):
  U5 AuditUnit ───┐                U4 BookingUnit ──┐
                   └─────────────────────────────────┘
  U3 SchedulingUnit ─┘ (build-time link to U4)
```

**Notes**:
- U3 is a library consumed by U4 at build time — no runtime ordering constraint, but U3 must be complete before U4 compiles.
- U4 depends on U5 for audit logging interface (compile-time) and U1/U2 at runtime.
- U5 depends only on U1 (admin auth for audit queries).
- No cycles — DAG is acyclic at build time.

---

## Per-Unit Bolt Detail

### Bolt U1: AuthUnit (`u1-auth`)

**Kind**: `service` | **Dependencies**: none | **Concurrency**: Set 1 (start immediately)

**Definition of Done**:
- [ ] `POST /auth/login` — employee/admin login → JWT access + refresh tokens
- [ ] `POST /auth/refresh` — token rotation
- [ ] `AuthComponent.validateToken(token)` — extracts user_id + role on every protected endpoint
- [ ] Role enforcement: admin endpoints return 403 for employee tokens
- [ ] Rate limit config stored in ConfigComponent (enforced at Gateway)
- [ ] Dev signing keys generated locally; production uses secrets manager
- [ ] Unit tests: TDD for token issuance/validation/refresh logic
- [ ] Integration tests: login → access protected endpoint → refresh → access again
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Owner**: Claimed dynamically by any developer (team ownership). No pre-assignment.

---

### Bolt U3: SchedulingUnit (`u3-scheduling`)

**Kind**: `library` | **Dependencies**: none at runtime (build-time link to U4) | **Concurrency**: Set 1 (start immediately)

**Definition of Done**:
- [ ] `validateBusinessHours(start, end, config)` — respects configurable days, times, timezone
- [ ] `checkOverlap(roomId, start, end, existingBookings)` — tsrange intersection logic
- [ ] `computeAvailability(roomIds, start, end, existingBookings)` — free/busy per room
- [ ] Adjacent booking semantics: end-exclusive (10:00 end ≠ 10:00 start overlap)
- [ ] All functions pure — no side effects, no DB calls, no external deps
- [ ] 100% unit test coverage (TDD — test-first for every function)
- [ ] All tests green; lint/typecheck pass
- [ ] Semantic versioned independently (`SchedulingKernelV1`, `V2`, ...)

**Owner**: Claimed dynamically by any developer (team ownership). No pre-assignment.

---

### Bolt U2: RoomUnit (`u2-room`)

**Kind**: `service` | **Dependencies**: U1 AuthUnit | **Concurrency**: Set 2 (after U1 complete)

**Definition of Done**:
- [ ] `GET /rooms` — list all active rooms (employee)
- [ ] `GET /rooms/{id}` — room details (employee)
- [ ] `POST /rooms` — create room (admin)
- [ ] `PUT /rooms/{id}` — update room (admin)
- [ ] `DELETE /rooms/{id}` — soft-delete/deactivate room (admin)
- [ ] Soft-delete blocked when active/future bookings exist (409 with blocking bookings)
- [ ] Seed script loads 5-10 rooms at deploy
- [ ] `RoomComponent.getRooms()` → Room[] (for U4 availability enrichment)
- [ ] `RoomComponent.getBookings(roomId, start, end)` → Booking[] (for U4 overlap check)
- [ ] Unit tests: TDD for room entity + repo; test-after for admin CRUD endpoints
- [ ] Integration tests: admin CRUD flow; employee query flow; soft-delete conflict
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Owner**: Claimed dynamically by any developer (team ownership). No pre-assignment. Depends on U1 complete.

---

### Bolt U5: AuditUnit (`u5-audit`)

**Kind**: `service` | **Dependencies**: U1 AuthUnit | **Concurrency**: Set 2 (after U1 complete)

**Definition of Done**:
- [ ] `AuditLog` entity + append-only repository (no update/delete)
- [ ] `AuditComponent.logEvent(event)` — sync call from U4 BookingUnit in same DB transaction
- [ ] `GET /audit` — paginated, filterable (admin only: action, user, room, date)
- [ ] Event types: `BookingCreated` (with idempotencyKey), `BookingCancelled` (with cancelledBy, reason)
- [ ] Unit tests: TDD for audit entity + repo; test-after for admin query endpoint
- [ ] Integration test: booking create/cancel → audit entry in same TX
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Owner**: Claimed dynamically by any developer (team ownership). No pre-assignment. Depends on U1 complete.

---

### Bolt U4: BookingUnit (`u4-booking`)

**Kind**: `service` | **Dependencies**: U1 AuthUnit, U2 RoomUnit, U3 SchedulingUnit (build-time), U5 AuditUnit | **Concurrency**: Set 3 (after U1 + U2 + U3 + U5 complete)

**Definition of Done**:
- [ ] `GET /rooms/availability?start=...&end=...` — availability query with room details
- [ ] `POST /bookings` — create booking (idempotent via Idempotency-Key header)
- [ ] `GET /bookings` — list my bookings (paginated) / all bookings (admin)
- [ ] `GET /bookings/{id}` — booking detail (owner or admin)
- [ ] `DELETE /bookings/{id}` — cancel booking (owner before start, admin anytime)
- [ ] `PUT /config/business-hours` — configure business hours (admin)
- [ ] `GET /config/rate-limit` — view rate limit config (admin)
- [ ] Calls SchedulingUnit (build-time) for overlap/availability/business-hours
- [ ] Calls RoomUnit (runtime) for room details & existing bookings
- [ ] Calls AuthUnit (runtime) for token validation on every request
- [ ] Calls AuditUnit (runtime, same transaction) for audit logging
- [ ] Idempotency via DB unique constraint; overlap prevention via SchedulingUnit + DB exclusion constraint
- [ ] Unit tests: TDD for domain logic (booking rules, overlap prevention)
- [ ] Integration tests: availability → book → cancel flow
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Owner**: Claimed dynamically by any developer (team ownership). No pre-assignment. Depends on U1, U2, U3, U5 complete.

---

## Execution Model: Unit-Major, Per-Stage Gate Rhythm

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Construction Iteration** | `unit-major` | One Unit at a time through all design stages + Code Generation |
| **Unit Ownership** | `team` | Units claimed dynamically from a shared pool; no pre-assignment |
| **Unit Gate Rhythm** | `per-stage` | Human approval at each stage checkpoint per Unit |
| **Walking Skeleton** | `off` | No gated skeleton; independent Units develop without blocking |
| **Integration Branch** | `main` | GitHub Flow — feature branches from `main`, merge via PR |
| **Merge** | PR → `main` after review | Main is always deployable |

**Workflow Per Unit**:
1. **Developer** claims an available Unit from the team pool (unit-major)
2. **Developer** works in their own workspace with their own AI agent
3. **Developer** implements Unit per Definition of Done
4. **Developer** runs local verification (verification command per checkpoint)
5. **Developer** opens PR to `main`
6. **Reviewer** reviews PR (per-stage gate rhythm)
7. **Reviewer** approves & merges to `main`
8. **Checkpoint**: Unit marked complete; dependent Units become claimable

**Monorepo integration (approved 2026-12-14)**: all Units target the npm workspaces layout (`apps/api` for service Units, `packages/scheduling` for U3; shared root config, single `package-lock.json`). Units generated before the integration commit (u1-auth, u3-scheduling) rebase onto `integration/monorepo` (→ merged to `main`), moving their code by `git mv` with implementations and tests unchanged, and regenerate their `source-manifest.json` paths after the move. Units not yet started (u2-room, u4-booking, u5-audit) generate code directly at the monorepo paths and never create root config files.

---

## Mock Replacement

Not applicable — walking skeleton is off. No mocked dependencies in Bolt U1/U4. Each Unit integrates with real dependencies once they are complete (U4 integrates with real U1, U2, U3, U5).

---

## Summary

| Bolt | Unit | Kind | Depends On | Concurrency Set | Estimated Effort |
|------|------|------|------------|-----------------|------------------|
| U1 | U1 AuthUnit | `service` | — | Set 1 (immediate) | M |
| U3 | U3 SchedulingUnit | `library` | — (build-time to U4) | Set 1 (immediate) | S |
| U2 | U2 RoomUnit | `service` | U1 | Set 2 (after U1) | S |
| U5 | U5 AuditUnit | `service` | U1 | Set 2 (after U1) | M |
| U4 | U4 BookingUnit | `service` | U1, U2, U3, U5 | Set 3 (after all deps) | L |

**Total**: 5 Unit-Bolts, concurrent where DAG allows, unit-major iteration, per-stage gate rhythm, skeleton off, GitHub Flow with `main` as integration branch, team ownership with dynamic Unit claiming.
