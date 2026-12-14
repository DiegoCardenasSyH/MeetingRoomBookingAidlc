# Entities — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Source**: unit-of-work.md, stories.md (US2.1–US2.5), requirements.md (FR2.x, FR1.4), components.md (RoomComponent), contract-summary.md (RoomServiceV1, Public API Room schemas)
> **Decisions**: functional-design-questions.md (Q1–Q7)

---

## Source of Truth

```yaml
entities:
  - name: Room
    identifier: room_id
    description: A bookable meeting room in the catalog; owned by RoomComponent (u2-room).
    attributes:
      - name: room_id
        logical_type: uuid
        required: true
        unique: true
        description: System-generated unique identifier; immutable.
        default: system-generated (UUID v4)
      - name: name
        logical_type: string
        required: true
        unique: true        # unique among ACTIVE rooms, case-insensitive, trimmed (Q1)
        min_length: 1
        max_length: 100
        constraints: [non-empty after trim, case-insensitive uniqueness against active rooms]
      - name: capacity
        logical_type: integer
        required: true
        min: 1
        max: 1000
      - name: location
        logical_type: string
        required: true
        min_length: 1
        max_length: 200
        constraints: [non-empty after trim]
      - name: status
        logical_type: enum
        allowed_values: [active, deactivated]
        required: true
        default: active
    entity_constraints:
      - name must be unique among rooms with status = active, compared case-insensitively after trimming leading/trailing whitespace (Q1)
      - capacity must be an integer between 1 and 1000 inclusive (Q5)
      - status transitions are active -> deactivated -> active (re-activation allowed, Q2); no other transitions
      - deactivation is refused while any booking on the room has not ended yet (Q3; see rules.md BR2.4)
    relationships:
      - target: Booking (owned by BookingComponent, u4-booking)
        cardinality: one-to-many
        direction: Room is referenced by many Bookings; a Room never holds a reference to a Booking
        note: RoomUnit reads the shared bookings table directly for confirmed bookings in a range (Q6); it does not own the entity.
```

---

## Human-Readable Summary

The unit owns exactly one entity:

| Entity | Identifier | Attributes | Notes |
|--------|-----------|------------|-------|
| Room | `room_id` (UUID) | name, capacity, location, status | Soft-deleted via `status: deactivated`; re-activable; name unique among active rooms (case-insensitive, trimmed) |

**Relationships**: Bookings (u4-booking) reference a room by `room_id`. RoomUnit does not own Booking; it reads the shared `bookings` table directly to answer `getBookings(roomId, start, end)` for confirmed bookings overlapping a range (Q6). No other entity is created, modified or owned by this unit. No UI-only entities are needed — this unit exposes endpoints only.

**Derived from answers**:
- Q1 → uniqueness constraint on `name` is active-only, case-insensitive, trimmed.
- Q2 → no admin visibility of deactivated rooms (hidden everywhere); re-activation via `PUT` with `status: active`.
- Q5 → attribute limits above are the complete validation set; no stricter constraints.
- Q7 → no seed entity or seed data; rooms are created through the admin API after deploy.
