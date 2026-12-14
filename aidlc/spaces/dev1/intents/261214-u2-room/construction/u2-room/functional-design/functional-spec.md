# Functional Specification — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Stories**: US2.1 View Room List, US2.2 View Room Details, US2.3 Admin Creates Room, US2.4 Admin Updates Room, US2.5 Admin Deactivates Room
> **Sources**: unit-of-work.md, stories.md, requirements.md, components.md, contract-summary.md, functional-design-questions.md (Q1–Q7)
> **Scope**: This file is the source of truth for the unit's workflows and the Room lifecycle state transitions. Data shape is in `entities.md` (source of truth); decision logic is in `rules.md` (source of truth); the ER view and rules summary below are derived views.

---

## Workflows

### WF2.1 — View Room List (US2.1) — employee or admin

1. Request `GET /rooms?page=1&pageSize=20` with a bearer token (Q4: paginated).
2. Validate the token (BR2.1). Fail: HTTP 401.
3. Query rooms with `status = active` (BR2.5), ordered by name, for the requested page (default page 1, default pageSize 20).
4. Return HTTP 200 with a pagination envelope: `{ rooms: [...], pagination: { page, pageSize, total } }`.
   - No rooms configured → empty `rooms` array with `total: 0` (AC2.1.3), not an error.

**Covers**: AC2.1.1, AC2.1.2, AC2.1.3.

### WF2.2 — View Room Details (US2.2) — employee or admin

1. Request `GET /rooms/{roomId}` with a bearer token.
2. Validate the token (BR2.1). Fail: HTTP 401.
3. Look up the room (BR2.8). Deactivated room or unknown ID → HTTP 404 (BR2.5: hidden for everyone, Q2).
4. Return HTTP 200 with room details: room_id, name, capacity, location, status.

**Covers**: AC2.2.1, AC2.2.2.

### WF2.3 — Admin Creates Room (US2.3)

1. Request `POST /rooms` with body `{ name, capacity, location }` and an admin token.
2. Validate the token; require role admin (BR2.2). Fail: 401 (no/invalid token) or 403 (employee).
3. Validate fields (BR2.7). Fail: HTTP 400 with the validation errors (AC2.3.2).
4. Check name uniqueness among active rooms, case-insensitive, trimmed (BR2.3). Fail: HTTP 409 (AC2.3.3).
5. Insert the room with generated room_id, status `active`. Return HTTP 201 with the room (AC2.3.1).

**Covers**: AC2.3.1, AC2.3.2, AC2.3.3.

### WF2.4 — Admin Updates Room (US2.4)

1. Request `PUT /rooms/{roomId}` with body `{ name?, capacity?, location?, status? }` and an admin token.
2. Validate token + role (BR2.2). Fail: 401/403.
3. Look up the room (BR2.8). Unknown ID → HTTP 404.
4. Validate provided fields (BR2.7). Fail: HTTP 400.
5. If `status: active` is set on a deactivated room (re-activation, Q2): apply the BR2.3 name check against active rooms. Collision → HTTP 409.
6. If the body sets `status: deactivated`: this is the deactivation workflow WF2.5's precondition check (BR2.4); blocking bookings → HTTP 409 with the blocking list.
7. Apply the update and return HTTP 200 with the updated room.

**Covers**: AC2.4.1, AC2.4.3; AC2.4.2 (deactivate-via-PUT shares BR2.4 with WF2.5).

### WF2.5 — Admin Deactivates Room (US2.5) — soft delete

1. Request `DELETE /rooms/{roomId}` with an admin token.
2. Validate token + role (BR2.2). Fail: 401/403.
3. Look up the room (BR2.8). Unknown ID → HTTP 404.
4. Check for any booking on the room with `end_time > now` (any booking that has not ended yet; a booking in progress also blocks — Q3, BR2.4).
   - Blocking bookings exist → HTTP 409 with the list of blocking bookings (IDs and time ranges) (AC2.5.2).
5. Set `status = deactivated`. Return HTTP 200 (room is soft-deleted; no row is removed).
6. The room disappears from `GET /rooms`, `getRooms()`, availability enrichment, and `GET /rooms/{id}` returns 404 (BR2.5, AC2.5.1, AC2.5.3).

**Covers**: AC2.5.1, AC2.5.2, AC2.5.3.

### WF2.6 — Component interface for consumers (RoomServiceV1)

1. `getRooms()` — returns all active rooms (BR2.5); empty array when none; never fails.
2. `getBookings(roomId, start, end)` — queries the shared `bookings` table directly (Q6) for `status = confirmed AND end_time > start AND start_time < end` (end-exclusive, FR3.6, BR2.9); empty array for an unknown room or no matches.
3. Both calls are in-process, synchronous, used by BookingUnit / AvailabilityComponent (u4-booking).

**Supports**: AC3.2.x and AC4.x integration (delivered by u4-booking); FR3.6.

---

## Room Lifecycle — State Machine

```mermaid
stateDiagram-v2
    [*] --> active: POST /rooms (admin, valid fields, unique active name)
    active --> deactivated: DELETE /rooms/{id} (admin, no booking that has not ended yet)
    active --> active: PUT /rooms/{id} (admin, fields updated, name check)
    deactivated --> active: PUT /rooms/{id} status:active (admin, name check passes)
    deactivated --> deactivated: PUT /rooms/{id} (field updates while hidden)
```

<!-- Text fallback: A Room starts as `active` when created by an admin. It becomes `deactivated` via admin DELETE when no booking on it is still open (none that has not ended). It returns to `active` via admin PUT with status: active if its name does not collide with another active room. While active, admin PUT updates its fields. Deactivated rooms are invisible to all queries. -->

**Transition rules** (source: rules.md BR2.3–BR2.6):
- `active → deactivated` refused while any booking on the room has not ended (BR2.4, Q3).
- Any transition into `active` re-runs the active-only name uniqueness check (BR2.3, Q1).
- No transition removes the Room row (soft model only).

---

## Derived View — Entity-Relationship Diagram (from entities.md)

```mermaid
erDiagram
    ROOM ||--o{ BOOKING : "is referenced by"
    ROOM {
        uuid room_id PK
        string name
        int capacity
        string location
        string status
    }
    BOOKING {
        uuid booking_id PK
        uuid room_id FK
    }
```

<!-- Text fallback: One Room is referenced by zero or more Bookings. Room carries room_id (key), name (unique among active rooms), capacity, location and status. Booking is owned by BookingComponent (u4-booking); RoomUnit only reads confirmed bookings from the shared table. -->

## Derived View — Rules Summary (from rules.md)

| Rule | Category | Trigger | Outcome |
|------|----------|---------|---------|
| BR2.1 | authorization | room read without valid token | 401 |
| BR2.2 | authorization | room write by non-admin | 403 |
| BR2.3 | constraint | name duplicates an active room (case-insensitive, trimmed) | 409 |
| BR2.4 | constraint | deactivation with any booking not yet ended | 409 + blocking list |
| BR2.5 | policy | deactivated room in any query | filtered / 404 on detail |
| BR2.6 | policy | PUT status: active on deactivated room | re-activates after name check |
| BR2.7 | validation | field limits exceeded (name ≤100, location ≤200, capacity 1–1000) | 400 |
| BR2.8 | validation | unknown room id (or deactivated on GET) | 404 |
| BR2.9 | calculation | getBookings for a range | confirmed, end-exclusive overlap set |

---

## Non-Goals

- No seed script in this unit: rooms are created through the admin API after deploy (Q7). The seed script moves to a later unit or the deployment stage.
- No admin listing of deactivated rooms (Q2).
- No pagination parameters beyond `page`/`pageSize` on room queries; rooms never expose booking data except through `getBookings`.
- No booking creation, cancellation, or availability computation in this unit (u4-booking).
