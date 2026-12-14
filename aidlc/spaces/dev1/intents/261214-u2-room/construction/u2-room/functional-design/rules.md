# Business Rules — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`)
> **Source**: stories.md (US2.1–US2.5), requirements.md (FR2.x, FR1.4, NFR2.1/2.2), components.md, contract-summary.md, functional-design-questions.md (Q1–Q7)
> **Rule IDs**: `BR2.{seq}` for this unit (group 2 = u2-room)

---

## Source of Truth

```yaml
rules:
  - id: BR2.1
    statement: Room catalog reads require an authenticated token.
    category: authorization
    applies_to: GET /rooms, GET /rooms/{id} (employee and admin)
    trigger: Any request to a room read endpoint
    logic: IF the bearer token does not validate THEN return HTTP 401 (ProblemDetails); no room data is returned.
    violation_behaviour: HTTP 401 Unauthorized with RFC 7807 ProblemDetails; no room data exposed.
    source: FR1.4, NFR2.1, US2.1

  - id: BR2.2
    statement: Room writes (create, update, deactivate) require the admin role.
    category: authorization
    applies_to: POST /rooms, PUT /rooms/{id}, DELETE /rooms/{id}
    trigger: Any request to a room write endpoint
    logic: IF the validated token's role is not admin THEN return HTTP 403 (ProblemDetails, "Admin access required"); the operation is not performed.
    violation_behaviour: HTTP 403 Forbidden with RFC 7807 ProblemDetails.
    source: US2.3, US2.4, US2.5, AC1.2.2, NFR2.2, Contract 5

  - id: BR2.3
    statement: Room names must be unique among active rooms, compared case-insensitively after trimming leading and trailing whitespace.
    category: constraint
    applies_to: POST /rooms and PUT /rooms/{id} (including re-activation via status: active, Q2)
    trigger: A write that sets a room's name
    logic: IF another room with status = active has the same trimmed, lowercased name THEN reject. Names of deactivated rooms do not reserve the name and may be reused.
    violation_behaviour: HTTP 409 Conflict with ProblemDetails naming the duplicate name (AC2.3.3).
    source: AC2.3.3, Q1, Q2

  - id: BR2.4
    statement: A room with any booking that has not ended yet cannot be deactivated.
    category: constraint
    applies_to: DELETE /rooms/{id} (soft-delete/deactivate)
    trigger: Admin requests deactivation of a room
    logic: IF any booking on the room has end_time > now (any booking that has not ended yet, no time cutoff — Q3) THEN reject deactivation. A booking in progress (started, not ended) also blocks (it has not ended).
    violation_behaviour: HTTP 409 Conflict with the list of blocking bookings (IDs and time ranges) per AC2.5.2.
    source: AC2.5.2, P8, Q3

  - id: BR2.5
    statement: Deactivated rooms are invisible to all clients and do not appear in any room query.
    category: policy
    applies_to: GET /rooms, GET /rooms/{id}, getRooms() interface, availability enrichment consumers
    trigger: Any room read
    logic: IF a room's status is deactivated THEN it is excluded from GET /rooms, getRooms() and availability enrichment; GET /rooms/{id} returns HTTP 404 for both employees and admins. Admin visibility of deactivated rooms is out of scope (Q2).
    violation_behaviour: n/a (filtering behaviour, not an error).
    source: AC2.5.3, FR2.3, Q2

  - id: BR2.6
    statement: Re-activation sets a deactivated room back to active, subject to the duplicate-name check.
    category: policy
    applies_to: PUT /rooms/{id} with status: active
    trigger: Admin updates a deactivated room with status: active
    logic: IF the deactivated room's name collides with an active room's name (BR2.3 check) THEN reject with 409; ELSE set status = active and the room reappears in queries.
    violation_behaviour: HTTP 409 on name collision; otherwise 200 with the updated room.
    source: Q2, contract RoomUpdateRequest.status, AC2.4.1

  - id: BR2.7
    statement: Room field validation is minimal and fixed.
    category: validation
    applies_to: POST /rooms, PUT /rooms/{id}
    trigger: A write request body
    logic: name required, non-empty after trim, max 100 chars; location required, non-empty after trim, max 200 chars; capacity required, integer 1–1000. No other constraints (Q5).
    violation_behaviour: HTTP 400 with ProblemDetails listing the validation errors (AC2.3.2).
    source: AC2.3.2, Q5

  - id: BR2.8
    statement: An unknown room ID returns 404.
    category: validation
    applies_to: GET /rooms/{id}, PUT /rooms/{id}, DELETE /rooms/{id}
    trigger: A path parameter naming no existing room (or a deactivated room on reads, per BR2.5)
    logic: IF no room with the given room_id exists (or it is deactivated on GET) THEN return HTTP 404 Not Found.
    violation_behaviour: HTTP 404 Not Found (ProblemDetails per the contract).
    source: AC2.2.2, AC2.4.3, Q2

  - id: BR2.9
    statement: getBookings(roomId, start, end) returns only confirmed bookings overlapping the range, read from the shared bookings table.
    category: calculation
    applies_to: RoomServiceV1.getBookings (consumed by BookingUnit/AvailabilityComponent)
    trigger: A consumer calls getBookings for a room and time range
    logic: Return bookings with status = confirmed AND end_time > start AND start_time < end (end-exclusive overlap semantics, FR3.6). Reads the shared bookings table directly; no delegation to BookingUnit (Q6). Returns an empty array for an unknown roomId or no matches (Contract 2 error behaviour).
    violation_behaviour: n/a (empty array per Contract 2).
    source: Contract 2 (RoomServiceV1), FR3.6, Q6
```

---

## Rules Summary

| Rule | Category | Applies to | One-line logic | Violation |
|------|----------|-----------|----------------|-----------|
| BR2.1 | authorization | room reads | Valid token required | 401 |
| BR2.2 | authorization | room writes | Admin role required | 403 |
| BR2.3 | constraint | create/update/re-activate | Name unique among active rooms (case-insensitive, trimmed) | 409 |
| BR2.4 | constraint | deactivate | Any booking not yet ended blocks deactivation | 409 + blocking list |
| BR2.5 | policy | all room reads | Deactivated rooms hidden everywhere | (filtering) |
| BR2.6 | policy | PUT status: active | Re-activation allowed, name check applies | 409 on collision |
| BR2.7 | validation | create/update | name ≤100, location ≤200, capacity 1–1000 | 400 + errors |
| BR2.8 | validation | paths with room id | Unknown room → 404 (deactivated → 404 on GET) | 404 |
| BR2.9 | calculation | getBookings | Confirmed, end-exclusive overlap, shared-table read | (empty array) |
