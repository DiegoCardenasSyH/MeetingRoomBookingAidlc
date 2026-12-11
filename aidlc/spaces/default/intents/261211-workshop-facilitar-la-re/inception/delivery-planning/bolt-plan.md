# Bolt Plan — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Sequencing**: Walking skeleton first → one Unit per Bolt
> **Execution**: Serial, unit-major, checkpoints enabled

---

## Bolt Sequence

| Bolt | Units | Walking Skeleton | Definition of Done | Confidence Hypothesis | Expected Demo |
|------|-------|------------------|-------------------|----------------------|---------------|
| **Bolt 1** | U4 BookingUnit (with mocked U2, mocked U1 Auth, mocked U5 Audit) | **Yes** — exercises full booking flow | - Booking create/cancel endpoints work<br>- Availability query returns mocked room data<br>- Idempotency key enforced<br>- Audit logged in same transaction (mocked)<br>- 80% coverage on new code<br>- All tests green | "The core booking flow (check availability → book → cancel) works end-to-end with mocked room data, mocked auth, and mocked audit. The SchedulingKernel overlap logic and DB exclusion constraint prevent double-bookings." | `GET /rooms/availability` → `POST /bookings` → `DELETE /bookings/{id}` — all succeed, overlap rejected (409), cancelled slot immediately available |
| **Bolt 2** | U1 AuthUnit | No | - Login issues JWT access + refresh tokens<br>- Token validation middleware extracts user_id + role<br>- Admin role enforced (403 for employee on admin endpoints)<br>- Token refresh rotation works<br>- 80% coverage on new code<br>- All tests green | "Authentication is solid: tokens issue/validate correctly, roles are extracted, admin endpoints are protected. Dev keys work locally; staging/prod will use secrets manager." | `POST /auth/login` → JWT → `GET /rooms` (authenticated) → `POST /auth/refresh` → new JWT |
| **Bolt 3** | U2 RoomUnit | No | - Room CRUD (admin): create, read, update, soft-delete<br>- Room list/detail (employee): read-only<br>- Soft-delete blocked when active/future bookings exist<br>- Seed script loads 5-10 rooms at deploy<br>- 80% coverage on new code<br>- All tests green | "Room catalog is fully manageable by admins and queryable by employees. Seeded data works at deploy. Soft-delete protects booking integrity." | `POST /rooms` (admin) → room created → `GET /rooms` (employee) → list includes new room → `DELETE /rooms/{id}` (admin, no bookings) → soft-deleted |
| **Bolt 4** | U3 SchedulingUnit (library) | No | - Business hours validation (configurable days, times, timezone)<br>- Overlap detection via tsrange intersection<br>- Availability computation (free/busy per room)<br>- Adjacent booking semantics (end-exclusive)<br>- 100% unit test coverage (pure functions, TDD)<br>- All tests green | "Pure scheduling logic is correct: overlap detection matches DB constraint, business hours configurable, availability computes correctly. Library consumed by U4 at build time." | Unit test suite passes (100% coverage). Manual: `checkOverlap` rejects overlapping, allows adjacent; `computeAvailability` returns correct free/busy; `validateBusinessHours` respects config |
| **Bolt 5** | U5 AuditUnit | No | - AuditLog entity + append-only repository<br>- `logEvent` called from BookingUnit in same transaction<br>- Admin-only paginated query with filters (action, user, room, date)<br>- 80% coverage on new code<br>- All tests green | "Audit trail is immutable, transactionally consistent with bookings, and queryable by admins. Compliance requirements met." | `POST /bookings` → `GET /audit` (admin) shows BookingCreated event → `DELETE /bookings/{id}` → `GET /audit` shows BookingCancelled event with same booking_id |

---

## Bolt Dependency Flow

```
Bolt 1 (U4 + mocks: U2 RoomUnit, U1 AuthUnit, U5 AuditUnit) 
    │
    ├──► Bolt 2 (U1 AuthUnit) — provides real auth for subsequent Bolts (replaces Bolt 1's mocked auth)
    │
    ├──► Bolt 3 (U2 RoomUnit) — replaces mocks in U4; needs U1 for admin auth
    │
    ├──► Bolt 4 (U3 SchedulingUnit) — library, no runtime deps; consumed by U4 at build time
    │
    └──► Bolt 5 (U5 AuditUnit) — provides real audit logging (replaces Bolt 1's mocked audit); needs U1 for admin auth

Note: Bolts 2-5 run serially after Bolt 1. Bolt 4 (U3) is a library linked at build time — no runtime ordering constraint, but scheduling logic validated before U4 integration completes.
```

---

## Walking Skeleton Note

**Walking Skeleton is OFF for workshop scope** (per team practices). Bolt 1 uses U4 BookingUnit with **mocked U2 RoomUnit** (in-memory room data) as the first integrated slice. The walking skeleton checkpoint is **not gated** — it runs as a regular Bolt. If you want a gated walking skeleton checkpoint, enable `skeleton: on` in the workshop scope definition.

The skeleton exercises: availability query → create booking → cancel booking (core user journey).

---

## Per-Bolt Detail

### Bolt 1: Walking Skeleton — U4 BookingUnit (with mocked U2, mocked U1 Auth, mocked U5 Audit)

**Units Bundled**: U4 BookingUnit (primary), U3 SchedulingUnit (build-time link)

**Mocks for Skeleton**:
- **Room data (U2 RoomUnit)**: in-memory array in BookingUnit (replaces U2 `getRooms()` and `getBookings()`) — **replaced in Bolt 3**
- **Authentication (U1 AuthUnit)**: simplified token validation middleware that accepts a test header (e.g., `X-Test-User: emp-123`, `X-Test-Role: employee|admin`) and returns a fixed user_id/role — **replaced in Bolt 2**
- **Audit logging (U5 AuditUnit)**: in-memory audit log store (replaces `AuditComponent.logEvent()`) — **replaced in Bolt 5**
- Room details in availability response: hardcoded in BookingUnit

**Definition of Done**:
- [ ] `GET /rooms/availability?start=...&end=...` returns mocked rooms with `available: true/false` (uses U3 for computation)
- [ ] `POST /bookings` creates booking with idempotency key, overlap check via U3, audit via mocked U5 (same TX simulation)
- [ ] `DELETE /bookings/{id}` cancels booking (owner before start, admin anytime), audit logged, slot freed immediately
- [ ] `GET /bookings` lists my bookings (paginated); `GET /bookings/{id}` returns details (owner or admin)
- [ ] `PUT /config/business-hours` (admin), `GET /config/rate-limit` (admin)
- [ ] Overlap prevention: DB exclusion constraint + U3 check both enforce (409 on conflict)
- [ ] Idempotency: same key + payload returns same booking (200); same key + different payload returns 409
- [ ] Unit tests: TDD for domain logic (U3 functions, U4 booking rules)
- [ ] Integration tests: availability → book → cancel flow
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Confidence Hypothesis**: The core booking flow works end-to-end with mocked room data, mocked auth, and mocked audit. SchedulingKernel overlap logic and DB exclusion constraint prevent double-bookings.

**Expected Demo**: 
```
1. GET /rooms/availability?start=2026-12-10T10:00:00Z&end=2026-12-10T11:00:00Z
   → Returns mocked rooms with available: true
2. POST /bookings {roomId: "room-1", start: "...", end: "..."} + Idempotency-Key + X-Test-User header
   → 201 Created with booking details
3. POST /bookings (same room/time) → 409 Conflict with conflicting booking details
4. DELETE /bookings/{id} → 204, slot immediately available
5. GET /rooms/availability (same range) → room now available: true
```

**Mock Replacement Schedule**:
| Mock | Replaced In | By |
|------|-------------|-----|
| U2 RoomUnit (room data, getBookings) | Bolt 3 | Real U2 RoomUnit |
| U1 AuthUnit (token validation) | Bolt 2 | Real U1 AuthUnit (JWT middleware) |
| U5 AuditUnit (logEvent, in-memory store) | Bolt 5 | Real U5 AuditUnit (DB transaction) |

---

### Bolt 2: U1 AuthUnit

**Units Bundled**: U1 AuthUnit

**Replaces**: Bolt 1's mocked authentication (test header middleware)

**Definition of Done**:
- [ ] `POST /auth/login` — employee/admin login → JWT access + refresh tokens
- [ ] `POST /auth/refresh` — token rotation (refresh token → new access + refresh)
- [ ] `AuthComponent.validateToken(token)` middleware — extracts user_id + role on every protected endpoint
- [ ] Role enforcement: admin endpoints return 403 for employee tokens
- [ ] Rate limit config stored in ConfigComponent (enforced at Gateway)
- [ ] Dev signing keys generated locally; production uses secrets manager
- [ ] Unit tests: TDD for token issuance/validation/refresh logic
- [ ] Integration tests: login → access protected endpoint → refresh → access again
- [ ] **Integration test**: Replace Bolt 1's test header middleware with real JWT validation on all U4 endpoints
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Confidence Hypothesis**: Authentication is solid — tokens issue/validate correctly, roles extracted, admin endpoints protected. Dev keys work locally; staging/prod uses secrets manager.

**Expected Demo**:
```
1. POST /auth/login {employeeId: "emp-123", password: "..."} → 200 {accessToken, refreshToken, user}
2. GET /rooms (with Bearer accessToken) → 200 [rooms]
3. POST /auth/refresh {refreshToken} → 200 {new accessToken, new refreshToken}
4. GET /rooms (with new accessToken) → 200
5. POST /auth/login (admin) → token with role=admin → POST /rooms (admin create) → 201
6. Employee token → POST /rooms (admin create) → 403 Forbidden
```

---

### Bolt 3: U2 RoomUnit

**Units Bundled**: U2 RoomUnit

**Depends On**: Bolt 2 (U1 AuthUnit for admin token validation)

**Replaces**: Bolt 1's mocked U2 RoomUnit (in-memory room data)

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
- [ ] **Integration test**: Replace Bolt 1's in-memory room data with real U2 RoomUnit calls in U4
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Confidence Hypothesis**: Room catalog is fully manageable by admins and queryable by employees. Seeded data works at deploy. Soft-delete protects booking integrity.

**Expected Demo**:
```
1. POST /rooms (admin) {name: "Conference A", capacity: 10, location: "Floor 1"} → 201
2. GET /rooms (employee) → 200 [room-1, room-2, ...]
3. GET /rooms/{id} → 200 {roomId, name, capacity, location, status: "active"}
4. PUT /rooms/{id} {capacity: 12} → 200 updated
5. POST /bookings (create booking for room) → 201
6. DELETE /rooms/{id} (admin) → 409 (blocked by active booking)
7. DELETE /bookings/{id} → 204
8. DELETE /rooms/{id} (admin) → 200 (soft-deleted, status: "deactivated")
9. GET /rooms → room no longer listed
```

---

### Bolt 4: U3 SchedulingUnit (Library)

**Units Bundled**: U3 SchedulingUnit (build-time dependency, no runtime)

**Definition of Done**:
- [ ] `validateBusinessHours(start, end, config)` — respects configurable days, times, timezone
- [ ] `checkOverlap(roomId, start, end, existingBookings)` — tsrange intersection logic
- [ ] `computeAvailability(roomIds, start, end, existingBookings)` — free/busy per room
- [ ] Adjacent booking semantics: end-exclusive (10:00 end ≠ 10:00 start overlap)
- [ ] All functions pure — no side effects, no DB calls, no external deps
- [ ] 100% unit test coverage (TDD — test-first for every function)
- [ ] All tests green; lint/typecheck pass
- [ ] Semantic versioned independently (`SchedulingKernelV1`, `V2`, ...)

**Confidence Hypothesis**: Pure scheduling logic is correct — overlap detection matches DB constraint, business hours configurable, availability computes correctly. Library consumed by U4 at build time.

**Expected Demo**: Unit test suite output showing 100% coverage and all tests passing.

---

### Bolt 5: U5 AuditUnit

**Units Bundled**: U5 AuditUnit

**Depends On**: Bolt 2 (U1 AuthUnit for admin token validation)

**Replaces**: Bolt 1's mocked U5 AuditUnit (in-memory audit log store)

**Definition of Done**:
- [ ] `AuditLog` entity + append-only repository (no update/delete)
- [ ] `AuditComponent.logEvent(event)` — sync call from U4 BookingUnit in same DB transaction
- [ ] `GET /audit` — paginated, filterable (admin only: action, user, room, date)
- [ ] Event types: `BookingCreated` (with idempotencyKey), `BookingCancelled` (with cancelledBy, reason)
- [ ] Unit tests: TDD for audit entity + repo; test-after for admin query endpoint
- [ ] Integration test: booking create/cancel → audit entry in same TX
- [ ] **Integration test**: Replace Bolt 1's in-memory audit store with real U5 AuditUnit (DB transaction)
- [ ] 80% line coverage on new code
- [ ] All tests green; lint/typecheck pass

**Confidence Hypothesis**: Audit trail is immutable, transactionally consistent with bookings, and queryable by admins. Compliance requirements met.

**Expected Demo**:
```
1. POST /bookings (create) → 201
2. GET /audit (admin) → 200 {entries: [{auditId, userId, action: "BookingCreated", roomId, startTime, endTime, timestamp, idempotencyKey}]}
3. DELETE /bookings/{id} → 204
4. GET /audit (admin) → 200 {entries: [..., {action: "BookingCancelled", cancelledBy: "emp-123"}]}
5. GET /audit?action=BookingCreated → filtered
6. Employee token → GET /audit → 403 Forbidden
```

---

## Summary

| Bolt | Primary Unit | Depends On | Walking Skeleton | Mocks in Bolt 1 | Replaces Mock In | Estimated Effort |
|------|--------------|------------|------------------|-----------------|------------------|------------------|
| 1 | U4 BookingUnit | — | **Yes** (mocked U2, U1, U5) | U2 RoomUnit, U1 AuthUnit, U5 AuditUnit | — | L |
| 2 | U1 AuthUnit | Bolt 1 | No | U1 AuthUnit (test header middleware) | Bolt 1 | M |
| 3 | U2 RoomUnit | Bolt 2 | No | U2 RoomUnit (in-memory room data) | Bolt 1 | S |
| 4 | U3 SchedulingUnit | Bolt 1 (build-time) | No | — | — | S |
| 5 | U5 AuditUnit | Bolt 2 | No | U5 AuditUnit (in-memory audit store) | Bolt 1 | M |

**Total**: 5 Bolts, serial execution, unit-major iteration with checkpoints enabled.