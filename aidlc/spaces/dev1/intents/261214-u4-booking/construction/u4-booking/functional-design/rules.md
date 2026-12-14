# Business Rules — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Source of truth**: the ```yaml block below; the table after it is a summary.
> **Upstream**: unit-of-work.md, unit-of-work-story-map.md, stories.md, requirements.md, components.md, contract-summary.md

## Source of Truth

```yaml
rules:
  - id: BR1.1
    statement: Only authenticated requests may create, view, list, or cancel bookings; the caller's identity comes from the validated JWT.
    category: authorization
    applies_to: BookingComponent (all endpoints)
    trigger: Any booking endpoint call
    logic: IF the token is missing or invalid THEN reject with HTTP 401 (RFC 7807), and do not process the request.
    violation_behaviour: HTTP 401 Unauthorized
    source: FR1.4, NFR2.1

  - id: BR1.2
    statement: A booking's time range must be valid and must fall inside business hours; a range entirely outside business hours or on a non-business day (holiday) is rejected.
    category: validation
    applies_to: BookingComponent (POST /bookings)
    trigger: Booking creation with start/end times
    logic: |
      IF end_time <= start_time THEN reject INVALID_RANGE.
      IF the entire [start, end) range lies outside the business-hours window,
      or falls on a non-business day per BusinessHoursConfig (days + timezone)
      or the Holiday calendar, THEN reject with HTTP 400 OUTSIDE_HOURS.
      IF the range partially overlaps business hours, the booking is allowed;
      only the in-hours portion is enforced for overlap and availability.
    violation_behaviour: HTTP 400 with RFC 7807 problem details
    source: FR3.2, FR3.4, AC3.1.3, Q2, Q6

  - id: BR1.3
    statement: A booking may not overlap a confirmed booking for the same room; overlap is checked in logic before insert and enforced again by a database exclusion constraint as a backstop.
    category: constraint
    applies_to: BookingComponent (POST /bookings)
    trigger: Booking creation
    logic: |
      IF SchedulingKernel.checkOverlap(room_id, start, end, existingConfirmedBookings) returns a conflict
      THEN reject with HTTP 409 and the conflicting booking's details.
      The DB exclusion constraint on (room_id, tsrange) where status = confirmed
      makes concurrent double-bookings impossible even when two requests race.
    violation_behaviour: HTTP 409 Conflict with conflicting booking details
    source: FR3.5, FR3.7, AC3.2.3, AC4.1.2

  - id: BR1.4
    statement: Adjacent bookings are allowed — the range is end-exclusive, so a booking ending at 10:00 does not conflict with one starting at 10:00.
    category: constraint
    applies_to: BookingComponent, SchedulingKernel usage
    trigger: Overlap check and DB exclusion constraint
    logic: IF one range's end equals the other's start THEN the ranges do NOT overlap.
    violation_behaviour: n/a (permitted)
    source: FR3.6, AC3.2.2

  - id: BR1.5
    statement: Booking creation is idempotent via the client-supplied Idempotency-Key; keys are unique for the life of the system.
    category: policy
    applies_to: BookingComponent (POST /bookings)
    trigger: Booking creation with an Idempotency-Key header
    logic: |
      IF the idempotency_key exists in the system THEN:
        IF the stored booking matches the request payload (same room, times) THEN
          return HTTP 200 with the original booking (no second booking created).
        ELSE (different payload for the same key) THEN return HTTP 409 Conflict.
      Keys are never purged; no cleanup job exists.
    violation_behaviour: HTTP 409 on key reuse with a different payload
    source: FR3.8, AC4.1.3, AC4.1.4, Q7

  - id: BR2.1
    statement: A booking's owner may cancel their own booking at any time before its start time; a meeting that has already started cannot be cancelled by its owner.
    category: policy
    applies_to: BookingComponent (DELETE /bookings/{id} as owner)
    trigger: Cancellation request by the booking's owner
    logic: |
      IF requester is the owner AND now < start_time THEN cancel the booking.
      IF now >= start_time THEN reject with HTTP 409 (cannot cancel an in-progress or past meeting).
      IF requester is not the owner AND not admin THEN reject with HTTP 403.
    violation_behaviour: HTTP 409 when already started; HTTP 403 when not the owner
    source: FR5.1, FR5.2, AC5.1.2, AC5.1.4

  - id: BR2.2
    statement: An admin may cancel any booking at any time, including one already in progress.
    category: authorization
    applies_to: BookingComponent (DELETE /bookings/{id} as admin)
    trigger: Cancellation request by an admin
    logic: IF requester role = admin THEN cancel the booking regardless of start time.
    violation_behaviour: n/a (permitted)
    source: FR5.4, AC5.2.1, AC5.2.2

  - id: BR2.3
    statement: Cancelling a booking frees its slot immediately — a cancelled booking never blocks a new booking or an availability query.
    category: constraint
    applies_to: BookingComponent, AvailabilityComponent
    trigger: Booking cancellation
    logic: |
      On cancel, set status = cancelled in the same transaction that writes the audit event;
      overlap checks and availability computations consider only status = confirmed bookings.
    violation_behaviour: n/a
    source: FR5.3, AC5.1.3

  - id: BR2.4
    statement: A cancellation may carry an optional reason in the DELETE body, accepted from any canceller (owner or admin), stored on the booking, and forwarded to the audit event.
    category: policy
    applies_to: BookingComponent (DELETE /bookings/{id})
    trigger: Cancellation request with an optional reason field
    logic: |
      IF the DELETE body carries a reason THEN store it on the booking (max 500 chars,
      immutable afterwards) and include it in the BookingCancelled audit event;
      otherwise omit it. The DELETE body is optional in all cases.
    violation_behaviour: n/a (reason is optional)
    source: AC5.2.3, Contract 4, Q4

  - id: BR3.1
    statement: Availability is computed per room for the requested range, considering only confirmed bookings, and the response enriches each room with its details (capacity, location); deactivated rooms never appear.
    category: calculation
    applies_to: AvailabilityComponent (GET /rooms/availability)
    trigger: Availability query with start/end
    logic: |
      Fetch active rooms from RoomComponent; for each, SchedulingKernel.computeAvailability
      decides free/busy for the range (end-exclusive semantics, BR1.4);
      respond with roomId, available flag, room details, and any conflicting booking.
    violation_behaviour: n/a
    source: FR4.1, FR4.2, FR4.3, AC3.1.1, AC3.2.1, AC3.1.4

  - id: BR3.2
    statement: An availability query is rejected as out of hours only when the entire requested range lies outside business hours or on a non-business day; a range straddling the edge is answered for its in-hours portion.
    category: validation
    applies_to: AvailabilityComponent (GET /rooms/availability)
    trigger: Availability query whose range crosses the business-hours boundary
    logic: |
      IF the whole range is outside the business-hours window, or the whole range is on a
      non-business day (per BusinessHoursConfig and Holidays), THEN reject with HTTP 400 OUTSIDE_HOURS.
      IF the range partially overlaps business hours THEN compute availability for the
      in-hours portion and mark results accordingly (HTTP 200).
    violation_behaviour: HTTP 400 only for fully out-of-hours ranges
    source: AC3.1.2, AC3.1.3, Q2

  - id: BR3.3
    statement: When a booking is rejected with HTTP 409, the response suggests up to 3 nearest free slots for the same requested room.
    category: calculation
    applies_to: BookingComponent (POST /bookings conflict path)
    trigger: Overlap rejection on booking creation
    logic: |
      Compute the nearest free slots (same duration as the request) for the requested
      room around the requested range via SchedulingKernel; return up to 3 in the
      409 response's suggestions field. Other rooms are not suggested (same room only).
    violation_behaviour: n/a
    source: AC4.5.1, AC4.5.2, Q3

  - id: BR4.1
    statement: Every booking creation and cancellation writes an audit event in the same database transaction; if the audit write fails, the booking operation rolls back.
    category: constraint
    applies_to: BookingComponent → AuditComponent (AuditServiceV1.logEvent)
    trigger: Booking created or cancelled
    logic: |
      BEGIN transaction → insert/update booking → logEvent(BookingCreated | BookingCancelled
      with user, room, time range, and reason/cancellation details) → COMMIT.
      Any failure rolls the whole transaction back: no booking without its audit entry and vice versa.
    violation_behaviour: Booking operation fails (HTTP 500 class) and nothing is persisted
    source: FR6.1, NFR2.4, Contract 4

  - id: BR4.2
    statement: Business hours are global (not per-room); only admins may update them; the default is Mon–Fri 08:00–18:00 in the configured timezone.
    category: policy
    applies_to: ConfigComponent (PUT /config/business-hours)
    trigger: Business-hours configuration change
    logic: |
      IF requester role ≠ admin THEN reject with HTTP 403.
      IF the timezone is not a valid IANA zone or end_time <= start_time THEN reject with HTTP 400.
      Otherwise update the single active configuration; domain components read it (cached with TTL).
    violation_behaviour: HTTP 403 for non-admin; HTTP 400 for invalid values
    source: US6.1, AC6.1.1, AC6.1.3, ASM3

  - id: BR4.3
    statement: Dates on the holiday calendar are treated as non-business days for booking validation and availability; the calendar is admin-managed (create, update, delete) and readable by any authenticated user.
    category: policy
    applies_to: ConfigComponent (/config/business-hours/holidays)
    trigger: Holiday CRUD and business-hours/availability validation
    logic: |
      IF requester role ≠ admin for a write THEN reject with HTTP 403.
      A holiday date behaves like a non-business day in BR1.2, BR3.2 and SchedulingKernel validation.
    violation_behaviour: HTTP 403 for non-admin writes
    source: Q6, Contract 7 (holiday endpoints), OQ1

  - id: BR4.4
    statement: This unit stores and serves the rate-limit configuration for booking endpoints; enforcement itself happens at the API gateway / auth middleware, keyed per user.
    category: policy
    applies_to: ConfigComponent (GET /config/rate-limit)
    trigger: Gateway or admin reading rate-limit settings
    logic: |
      Admin-only update path exists outside this unit's v1 surface (gateway config);
      this unit serves the active values (requests_per_minute, window_seconds; default 10/min per user).
      Non-admin readers receive the current values; enforcement is never performed here.
    violation_behaviour: n/a
    source: US6.2, NFR2.3, AC6.2.1–AC6.2.3 (enforcement is U1/infra)

  - id: BR5.1
    statement: Listing is owner-scoped for employees (their own bookings only) and unrestricted for admins (all bookings, optionally filtered by user); results are paginated with `page` and `pageSize` (default page size 20).
    category: policy
    applies_to: BookingComponent (GET /bookings)
    trigger: Booking list request
    logic: |
      IF role = employee THEN return only the requester's bookings.
      IF role = admin THEN return all bookings; an optional user_id filter narrows to that user.
      An employee sending a user_id filter targeting another user receives HTTP 403.
      Pagination: page (default 1) + pageSize (default 20); `page`/`pageSize` are the accepted
      parameter names (supersedes the story's `limit` wording).
    violation_behaviour: HTTP 403 for employee cross-user filtering
    source: US4.3, US4.4, AC4.3.1–AC4.3.3, AC4.4.1–AC4.4.3, Q5

  - id: BR5.2
    statement: A booking's details are visible to its owner and to admins only.
    category: authorization
    applies_to: BookingComponent (GET /bookings/{id})
    trigger: Booking detail request
    logic: IF requester is the owner OR role = admin THEN return details; ELSE reject.
    violation_behaviour: HTTP 403 for others; HTTP 404 for an unknown booking ID
    source: AC4.2.1–AC4.2.3, NFR2.2
```

## Rules Summary

| ID | Category | In one line | On violation |
|----|----------|-------------|--------------|
| BR1.1 | authorization | Authenticated requests only; identity from JWT | 401 |
| BR1.2 | validation | Range valid + inside business hours; fully-outside or holiday ranges rejected; partial ranges allowed | 400 |
| BR1.3 | constraint | No overlap with a confirmed booking for the same room (logic check + DB exclusion constraint) | 409 |
| BR1.4 | constraint | End-exclusive ranges; adjacent bookings allowed | — |
| BR1.5 | policy | Idempotent create via permanent Idempotency-Key | 409 on key reuse with different payload |
| BR2.1 | policy | Owner cancels before start only | 409 once started; 403 for non-owner |
| BR2.2 | authorization | Admin cancels any booking, anytime | — |
| BR2.3 | constraint | Cancelled slots are immediately free | — |
| BR2.4 | policy | Optional immutable cancel reason, forwarded to audit | — |
| BR3.1 | calculation | Availability per active room from confirmed bookings, enriched with room details | — |
| BR3.2 | validation | Availability 400 only when wholly out of hours; straddling ranges answered for the in-hours portion | 400 |
| BR3.3 | calculation | 409 responses suggest up to 3 nearest same-room free slots | — |
| BR4.1 | constraint | Audit event in the same transaction; failure rolls back the booking | 500-class failure |
| BR4.2 | policy | Global business hours, admin-only update, Mon–Fri 08:00–18:00 default | 403 / 400 |
| BR4.3 | policy | Holidays are non-business days; admin-managed calendar | 403 |
| BR4.4 | policy | Rate-limit config stored/served here; enforced at the gateway | — |
| BR5.1 | policy | Employee sees own list, admin sees all; `page`/`pageSize` pagination | 403 |
| BR5.2 | authorization | Booking detail: owner or admin only | 403 / 404 |
