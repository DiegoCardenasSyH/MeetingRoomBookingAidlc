# Entity Model — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: Unit-of-work, component catalogue (SchedulingKernel), user answers to functional design questions

The SchedulingKernel is a pure scheduling logic library. It owns **no persistent entities** — it operates on data shapes passed by callers (BookingUnit and AvailabilityComponent) at compile/build time. All persistence (Room, Booking, AuditLog, User) is owned by other components.

## Source-of-Truth

```yaml
entities:
  - name: SchedulingKernel
    kind: library-component
    owned_by: u3-scheduling
    persistent: false
    description: >
      Pure domain logic component for scheduling. Owns no entities. All data
      (room IDs, time ranges, existing bookings, business hours config) is
      passed as parameters. No side effects, no DB calls, fully unit-testable.
    attributes: []
    references: []
  - name: Conflict
    kind: value-object
    owned_by: SchedulingKernel
    persistent: false
    description: >
      Result of overlap check. Describes the conflicting booking when an
      overlap is detected.
    attributes:
      - name: bookingId
        type: string
        required: true
      - name: roomId
        type: string
        required: true
      - name: startTime
        type: datetime
        required: true
      - name: endTime
        type: datetime
        required: true
    references: []
  - name: RoomAvailability
    kind: value-object
    owned_by: SchedulingKernel
    persistent: false
    description: >
      Result of availability computation for a single room. Includes whether
      the room is available and, when unavailable, the conflicting booking.
    attributes:
      - name: roomId
        type: string
        required: true
      - name: available
        type: boolean
        required: true
      - name: conflictingBooking
        type: Conflict
        required: false
    references: []
  - name: ValidationResult
    kind: value-object
    owned_by: SchedulingKernel
    persistent: false
    description: >
      Result of business hours validation. Indicates whether the time range is
      valid, with a reason when invalid.
    attributes:
      - name: valid
        type: boolean
        required: true
      - name: reason
        type: 'OUTSIDE_HOURS | INVALID_RANGE'
        required: false
    references: []
  - name: BusinessHoursConfig
    kind: value-object
    owned_by: ConfigComponent (passed to SchedulingKernel as parameter)
    persistent: false
    description: >
      Business hours configuration. Read-only for SchedulingKernel. Provided
      as a parameter on each call.
    attributes:
      - name: days
        type: string[]
        required: true
        allowed_values: ['monday','tuesday','wednesday','thursday','friday','saturday','sunday']
      - name: startTime
        type: string
        required: true
        format: 'HH:MM'
      - name: endTime
        type: string
        required: true
        format: 'HH:MM'
      - name: timezone
        type: string
        required: true
        format: IANA timezone
    references: []
```

## Summary

The SchedulingKernel owns no persistent entities. It is a pure function library that:
- Receives `Conflict`, `RoomAvailability`, `ValidationResult`, and `BusinessHoursConfig` as value-object data shapes
- Produces `Conflict | null` from `checkOverlap`, `RoomAvailability[]` from `computeAvailability`, and `ValidationResult` from `validateBusinessHours`
- All persistent entities (Room, Booking, User, AuditLog) are owned by RoomComponent, BookingComponent, AuthComponent, and AuditComponent respectively
