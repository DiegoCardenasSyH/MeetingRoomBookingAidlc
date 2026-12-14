# Functional Design Questions — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Stories**: US2.1 View Room List, US2.2 View Room Details, US2.3 Admin Creates Room, US2.4 Admin Updates Room, US2.5 Admin Deactivates Room
> **Answers**: all 7 answered by the person (self-guided file edit)

The unit definition, stories, requirements, components and contracts already settle most of this unit's design. These questions cover only the genuine gaps the upstream artifacts leave open.

---

## Q1. [Product owner] Duplicate room name rule (US2.3 / AC2.3.3)

AC2.3.3 says creating a room with a duplicate name returns HTTP 409. The stories do not say what "duplicate" compares against.

- **A. Active rooms only** — a name may be reused after its room is deactivated; deactivated rooms are invisible, so reusing their names causes no confusion. Comparison is case-insensitive, ignoring leading/trailing spaces.
- **B. All rooms ever created** — names stay reserved even after deactivation, so history and reports keep unique names. Case-insensitive, trimmed.
- **C. Case-sensitive, active only** — "Room A" and "room a" are different rooms.
- **X. Other (please specify)**

**[Answer]:** **A. Active rooms only** — a name may be reused after its room is deactivated; deactivated rooms are invisible, so reusing their names causes no confusion. Comparison is case-insensitive, ignoring leading/trailing spaces.

---

## Q2. [Developer] Deactivated room visibility and re-activation (US2.5)

`GET /rooms` excludes deactivated rooms. `RoomUpdateRequest` in the contract carries a `status` field, which implies a deactivated room can be set back to `active`.

- **A. Deactivated rooms are fully hidden and can be re-activated** — `GET /rooms/{id}` returns 404 for a deactivated room (employees and admins); the admin list of deactivated rooms is out of scope; `PUT /rooms/{id}` with `status: active` re-activates it, subject to the duplicate-name check.
- **B. Admins still see deactivated rooms** — `GET /rooms/{id}` returns the room with its status for admin tokens, 404 for employees; re-activation as in A.
- **C. Deactivation is final** — no re-activation; a mistakenly deactivated room is replaced by a new one.
- **X. Other (please specify)**

**[Answer]:** **A. Deactivated rooms are fully hidden and can be re-activated** — `GET /rooms/{id}` returns 404 for a deactivated room (employees and admins); the admin list of deactivated rooms is out of scope; `PUT /rooms/{id}` with `status: active` re-activates it, subject to the duplicate-name check.

---

## Q3. [Product owner] Deactivation conflict window (US2.5 / AC2.5.2)

AC2.5.2 blocks deactivation when a room has active or future bookings, returning 409 with the list of blocking bookings. How far into the future does "future" reach?

- **A. Any booking that has not ended yet** — a booking tomorrow morning blocks deactivation today; no time cutoff.
- **B. Any booking within a fixed window (e.g. 30 days)** — bookings further out are cancelled automatically on deactivation instead.
- **C. Only bookings that have not started yet** — a booking in progress (started but not ended) does not block deactivation.
- **X. Other (please specify)**

**[Answer]:** **A. Any booking that has not ended yet** — a booking tomorrow morning blocks deactivation today; no time cutoff.

---

## Q4. [Developer] Room list shape (US2.1 / FR2.3)

The contract returns `GET /rooms` as a plain array of rooms; with 5–10 pilot rooms this is small.

- **A. Plain array, no pagination** — matches the contract as written; the room count stays small for the pilot; add pagination later if it grows.
- **B. Paginated like bookings** — page/pageSize parameters with a pagination envelope, even though the contract does not show one.
- **X. Other (please specify)**

**[Answer]:** **B. Paginated like bookings** — page/pageSize parameters with a pagination envelope, even though the contract does not show one.

---

## Q5. [Developer] Field validation limits (US2.3 / AC2.3.2)

AC2.3.2 requires HTTP 400 with validation errors for missing required fields. The schemas set only `capacity` minimum 1. What limits apply?

- **A. Minimal, from the contract** — name required, non-empty, max 100 chars; location required, non-empty, max 200 chars; capacity required, integer, 1–1000. No other constraints.
- **B. Stricter** — also restrict name to printable characters and forbid control characters in location; capacity max 100 (typical boardroom).
- **C. Defer to Code Generation** — design stage records only the contract-level requiredness; exact limits are a code-generation concern.
- **X. Other (please specify)**

**[Answer]:** **A. Minimal, from the contract** — name required, non-empty, max 100 chars; location required, non-empty, max 200 chars; capacity required, integer, 1–1000. No other constraints.

---

## Q6. [Developer] How getBookings reaches booking data (RoomServiceV1 contract)

`RoomServiceV1.getBookings(roomId, start, end)` returns confirmed bookings, but RoomUnit does not own the Booking entity — BookingUnit does. In the monolith they share one database.

- **A. Shared-database read, confirmed only** — RoomUnit queries the shared `bookings` table directly for `status = confirmed` and `end_time > start AND start_time < end`, so the catalog unit can answer without owning the entity.
- **B. RoomUnit delegates to BookingUnit** — RoomUnit does not read bookings at all; `getBookings` is a thin pass-through call into BookingComponent, keeping every table read with its owning unit.
- **X. Other (please specify)**

**[Answer]:** **A. Shared-database read, confirmed only** — RoomUnit queries the shared `bookings` table directly for `status = confirmed` and `end_time > start AND start_time < end`, so the catalog unit can answer without owning the entity.

---

## Q7. [Product owner] Seed data (unit-of-work: "Room data seeded at deploy")

The unit plans a seed script of 5–10 rooms at deploy.

- **A. Seed 6 representative rooms in the deploy script** — names like "Conference A"…, varied capacities (4–20), locations on two floors; the exact list is finalized at Code Generation.
- **B. Seed 3 minimal rooms for the pilot demo** — smallest set that demonstrates the catalog.
- **C. No seed in this unit** — rooms are created through the admin API after deploy; the seed script moves to a later unit or deployment stage.
- **X. Other (please specify)**

**[Answer]:** **C. No seed in this unit** — rooms are created through the admin API after deploy; the seed script moves to a later unit or deployment stage.

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
