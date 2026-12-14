# Functional Specification — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Source of truth**: this file for workflows and state machines. Data shape lives in `entities.md`, decision logic in `rules.md`.
> **Upstream**: unit-of-work.md, unit-of-work-story-map.md, stories.md, requirements.md, components.md, contract-summary.md
> **Stories implemented by this Unit**: US3.1, US3.2, US4.1, US4.2, US4.3, US4.4, US4.5, US5.1, US5.2, US6.1

## Components in this Unit

- **BookingComponent** — booking lifecycle (create, view, list, cancel)
- **AvailabilityComponent** — availability queries with room enrichment
- **ConfigComponent** — business hours, rate-limit settings, holiday calendar

Runtime collaborators (outside this unit, per `contract-summary.md`): AuthUnit (`AuthServiceV1.validateToken`, every request), RoomUnit (`RoomServiceV1.getRooms`/`getBookings`), AuditUnit (`AuditServiceV1.logEvent`, same transaction); build-time: SchedulingUnit (`SchedulingKernelV1` pure functions).

## Workflow 1: Create Booking (US4.1, US4.5)

`POST /bookings` with `Idempotency-Key` header and body `{roomId, startTime, endTime}`.

1. Validate the JWT (AuthServiceV1). Invalid/expired → 401.
2. Validate the request shape: room exists and is active (unknown/inactive → 404), `start < end` at minute precision (else 400 INVALID_RANGE), idempotency key present (else 400).
3. **Idempotency check**: look up the idempotency key.
   - Key exists with the same payload → return HTTP 200 with the original booking (no new row).
   - Key exists with a different payload → HTTP 409.
4. Load confirmed bookings for the room overlapping the range (RoomServiceV1.getBookings) and read BusinessHoursConfig + Holiday calendar (ConfigComponent, cached).
5. Validate business hours: if the entire range lies outside the window or on a non-business day → HTTP 400 OUTSIDE_HOURS. A straddling range proceeds with its in-hours portion (BR1.2).
6. Call `SchedulingKernelV1.checkOverlap`. Conflict → HTTP 409 with the conflicting booking details and `suggestions` (up to 3 nearest free slots for the same room, per BR3.3).
7. In **one DB transaction**: insert the Booking (status `confirmed`; the exclusion constraint on `(room_id, tsrange)` is the concurrency backstop — a lost race surfaces as a constraint violation mapped to the same 409 + suggestions response) and call `AuditServiceV1.logEvent(BookingCreated)`. Any failure rolls back both.
8. Return HTTP 201 with the booking.

## Workflow 2: Cancel Booking (US5.1, US5.2)

`DELETE /bookings/{id}` with optional body `{reason}`.

1. Validate the JWT → 401 if invalid.
2. Load the booking; unknown ID → 404.
3. Authorize: owner or admin; anyone else → 403.
4. Policy: owner may cancel only while `now < start_time` (otherwise 409, BR2.1); admin may cancel anytime including in-progress (BR2.2). Already-cancelled bookings are idempotently confirmed (200, no further change).
5. In one DB transaction: set `status = cancelled`, store the optional immutable `reason` (BR2.4), and call `logEvent(BookingCancelled)` with canceller identity and reason. Failure rolls back.
6. Return HTTP 200; the slot is immediately bookable again (BR2.3).

## Workflow 3: Availability Query (US3.1, US3.2)

`GET /rooms/availability?start=...&end=...`

1. Validate the JWT → 401 if invalid.
2. Validate the range (`start < end`, else 400).
3. Business-hours check per BR3.2: wholly outside hours or wholly on a non-business day → 400 OUTSIDE_HOURS; straddling → compute for the in-hours portion.
4. Fetch active rooms (RoomServiceV1.getRooms) and their confirmed bookings in the range.
5. `SchedulingKernelV1.computeAvailability` decides `available: true/false` per room (end-exclusive, BR1.4), including any conflicting booking.
6. Return HTTP 200: rooms with availability plus room details (capacity, location) for selection (BR3.1).

## Workflow 4: List and View Bookings (US4.2, US4.3, US4.4)

- `GET /bookings?page=1&pageSize=20` — employees receive their own bookings paginated; admins receive all bookings, optionally filtered by `user_id` (employee cross-user filter → 403). Parameter names are `page`/`pageSize` per the approved contract (BR5.1).
- `GET /bookings/{id}` — owner or admin (BR5.2); 404 unknown, 403 otherwise.

## Workflow 5: Configuration (US6.1)

- `PUT /config/business-hours` — admin only (403 otherwise); validates days/time/IANA timezone (400 on invalid); updates the singleton config; readers pick it up via TTL cache.
- `GET|POST|PUT|DELETE /config/business-hours/holidays` — admin CRUD (403 otherwise); holidays act as non-business days (BR4.3).
- `GET /config/rate-limit` — serves the active rate-limit settings; enforcement lives at the gateway (BR4.4).

## State Machine: Booking

```mermaid
stateDiagram-v2
    [*] --> confirmed : POST /bookings (validated, idempotent)
    confirmed --> confirmed : time passes (no job; past is a query view)
    confirmed --> cancelled : DELETE (owner before start / admin anytime)
    cancelled --> [*]
```

<!-- Text fallback: A booking starts as confirmed when created. It stays confirmed when its end time passes (no status change; "past" is derived by query). From confirmed it can move to cancelled by an owner-before-start or admin-anytime cancellation. Cancelled is terminal. -->

- Statuses are exactly `confirmed` and `cancelled` (Q1). No background job transitions past bookings; "past" is a time comparison at query time.
- `cancelled` is terminal; it never returns to `confirmed`.
- `cancellation_reason` is written once at cancellation and immutable afterwards.

## Derived View: Entity Relationships

```mermaid
erDiagram
    BOOKING }o--|| ROOM : "belongs to (RoomComponent)"
    BOOKING }o--|| USER : "made by (AuthComponent)"
    BOOKING ||--o{ AUDITLOG : "emits (AuditComponent, same TX)"
    BUSINESSHOURSCONFIG ||--o{ BOOKING : "validates (ConfigComponent)"
    HOLIDAY ||--o{ BOOKING : "blocks as non-business day (ConfigComponent)"
    RATELIMITCONFIG ||--o{ BOOKING : "limits via gateway (ConfigComponent)"
```

<!-- Text fallback: A Booking references exactly one Room and one User, emits one or more AuditLog entries in the same transaction, and is validated against the single BusinessHoursConfig, the Holiday calendar, and the RateLimitConfig. Room, User, and AuditLog are owned by other units; this unit references them by ID. -->

## Derived View: Rules Summary

| ID | Category | In one line |
|----|----------|-------------|
| BR1.1 | authorization | Authenticated requests only |
| BR1.2 | validation | Range inside business hours; wholly-outside/holiday rejected |
| BR1.3 | constraint | No overlapping confirmed bookings (logic + DB constraint) |
| BR1.4 | constraint | End-exclusive; adjacent allowed |
| BR1.5 | policy | Idempotent create via permanent key |
| BR2.1 | policy | Owner cancels before start only |
| BR2.2 | authorization | Admin cancels anytime |
| BR2.3 | constraint | Cancelled slots immediately free |
| BR2.4 | policy | Optional immutable cancel reason, audited |
| BR3.1 | calculation | Availability per active room with details |
| BR3.2 | validation | Availability 400 only when wholly out of hours |
| BR3.3 | calculation | 409 suggests up to 3 same-room slots |
| BR4.1 | constraint | Audit in the same transaction |
| BR4.2 | policy | Global business hours, admin-only |
| BR4.3 | policy | Holidays are non-business days |
| BR4.4 | policy | Rate-limit config served here, enforced at gateway |
| BR5.1 | policy | Owner-scoped list, admin all; page/pageSize |
| BR5.2 | authorization | Detail: owner or admin |

Full rule statements: `rules.md`. Data shapes and constraints: `entities.md`.

## Implementation Sequencing Note (from unit-of-work.md)

Phase 1 mocks RoomUnit (in-memory room data, stub availability) so the booking flow is exercised end to end; Phase 2 replaces the mocks with the real RoomServiceV1 calls and adds the remaining endpoints (list/detail, config, suggestions). Behaviour above is the final integrated behaviour.

## Errors (RFC 7807, per Contract 7)

| Situation | Status | Problem type |
|---|---|---|
| Missing/invalid/expired token | 401 | unauthorized |
| Not owner / not admin | 403 | forbidden |
| Invalid range, invalid timezone, wholly out of hours | 400 | invalid-range / outside-hours |
| Overlap or idempotency-key misuse | 409 | overlap |
| Owner cancels an already-started meeting | 409 | cannot-cancel |
| Unknown room/booking | 404 | not-found |

No stack traces reach clients (NFR2.5); all errors use the shared Problem Details shape.
