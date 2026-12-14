# Entities — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Source of truth**: the ```yaml block below; the prose after it is a summary.
> **Upstream**: unit-of-work.md, unit-of-work-story-map.md, stories.md, requirements.md, components.md, contract-summary.md

## Source of Truth

```yaml
entities:
  - name: Booking
    owned_by: BookingComponent
    identifier: booking_id
    description: >
      A room reservation made by an authenticated user for a half-open time
      range [start, end) in UTC. Created idempotently via a client-supplied
      idempotency key; cancelled (never deleted) by its owner before start or
      by an admin anytime.
    attributes:
      - name: booking_id
        logical_type: uuid
        required: true
        unique: true
        generated: true
      - name: room_id
        logical_type: uuid
        required: true
        references: Room.room_id (owned_by RoomComponent)
      - name: user_id
        logical_type: uuid
        required: true
        references: User.employee_id (owned_by AuthComponent)
      - name: start_time
        logical_type: timestamp (UTC, minute precision)
        required: true
        constraints: start_time < end_time; minute precision, no seconds
      - name: end_time
        logical_type: timestamp (UTC, minute precision)
        required: true
        constraints: end_time > start_time; exclusive boundary
      - name: status
        logical_type: enum
        required: true
        allowed_values: [confirmed, cancelled]
        default: confirmed
      - name: idempotency_key
        logical_type: uuid
        required: true
        unique: true
        constraints: unique for the life of the system (no purge job)
      - name: cancellation_reason
        logical_type: string (optional)
        required: false
        max_length: 500
        constraints: set only at cancellation, immutable afterwards
      - name: created_at
        logical_type: timestamp (UTC)
        required: true
        generated: true
    entity_constraints:
      - start_time < end_time (INVALID_RANGE otherwise)
      - DB exclusion constraint on (room_id, tsrange [start_time, end_time)) for status = confirmed — prevents overlapping confirmed bookings for the same room
      - DB unique constraint on idempotency_key — permanent
    relationships:
      - entity: Room (RoomComponent)
        cardinality: many-to-one
        direction: Booking belongs to one Room
      - entity: User (AuthComponent)
        cardinality: many-to-one
        direction: Booking is made by one User
      - entity: AuditLog (AuditComponent)
        cardinality: one-to-many
        direction: Booking actions emit AuditLog entries in the same transaction

  - name: BusinessHoursConfig
    owned_by: ConfigComponent
    identifier: config_key
    description: >
      Global (not per-room) business hours: which days count as business days,
      the daily open window, and the timezone the window is expressed in.
      Single active row; admin writes, domain components read.
    attributes:
      - name: config_key
        logical_type: string
        required: true
        unique: true
        constraints: singleton row (e.g. 'business-hours')
      - name: days
        logical_type: list<enum>
        required: true
        allowed_values: [monday, tuesday, wednesday, thursday, friday, saturday, sunday]
        default: [monday, tuesday, wednesday, thursday, friday]
      - name: start_time
        logical_type: time (HH:MM)
        required: true
        default: "08:00"
      - name: end_time
        logical_type: time (HH:MM)
        required: true
        default: "18:00"
        constraints: end_time > start_time
      - name: timezone
        logical_type: string (IANA timezone)
        required: true
        constraints: must be a valid IANA zone (invalid → HTTP 400)
    entity_constraints:
      - Only one active configuration row exists
      - Writes restricted to admin (HTTP 403 otherwise)
    relationships: []

  - name: RateLimitConfig
    owned_by: ConfigComponent
    identifier: config_key
    description: >
      Per-user rate-limit settings for booking endpoints. Stored and served by
      this unit; enforcement happens at the API gateway / auth middleware.
    attributes:
      - name: config_key
        logical_type: string
        required: true
        unique: true
        constraints: singleton row (e.g. 'rate-limit')
      - name: requests_per_minute
        logical_type: integer
        required: true
        min: 1
        default: 10
      - name: window_seconds
        logical_type: integer
        required: true
        min: 1
        default: 60
    entity_constraints:
      - Writes restricted to admin (HTTP 403 otherwise)
    relationships: []

  - name: Holiday
    owned_by: ConfigComponent
    identifier: date
    description: >
      A calendar date on which no business hours apply (treated as a
      non-business day for validation and availability). Admin CRUD via
      /config/business-hours/holidays.
    attributes:
      - name: date
        logical_type: date
        required: true
        unique: true
      - name: name
        logical_type: string
        required: true
        max_length: 200
    entity_constraints:
      - Writes restricted to admin (HTTP 403 otherwise)
    relationships: []
```

## Entity Set Summary

- **Booking** (BookingComponent) — the core record: room + user + UTC half-open range, `confirmed`/`cancelled` status, permanent idempotency key, optional immutable cancellation reason. Overlap and idempotency are enforced at the database (exclusion + unique constraints), not just in logic.
- **BusinessHoursConfig** (ConfigComponent) — global singleton: business days, daily window, IANA timezone. Defaults to Mon–Fri 08:00–18:00.
- **RateLimitConfig** (ConfigComponent) — global singleton: requests per minute and window; consumed by the gateway.
- **Holiday** (ConfigComponent) — admin-managed dates treated as non-business days.

Room and User are referenced by ID but owned by RoomComponent (u2-room) and AuthComponent (u1-auth); this unit never writes them. AuditLog is written by AuditComponent (u5-audit) within the booking transaction.
