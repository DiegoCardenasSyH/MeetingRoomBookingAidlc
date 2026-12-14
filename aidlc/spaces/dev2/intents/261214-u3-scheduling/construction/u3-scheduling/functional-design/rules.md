# Business Rules — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: Requirements (FR3.x, FR4.x), user answers to functional design questions Q1–Q11

## Source-of-Truth

```yaml
rules:
  - id: BR3.1
    category: constraint
    applies_to: SchedulingKernel.validateBusinessHours
    trigger: A time range is submitted for business hours validation
    logic: >
      IF the time range falls entirely within configured business hours
      (Mon-Fri 08:00–18:00 default, configurable) THEN return { valid: true }.
      IF any part of the range falls outside business hours THEN return
      { valid: false, reason: 'OUTSIDE_HOURS' }.
      Boundary rule: 17:59–18:00 is valid (end-exclusive), 18:00–18:01 is invalid.
    violation_behaviour: Reject the request with business hours violation error.
    source: FR3.4, Q1, Q2, Q11(e)
  - id: BR3.2
    category: validation
    applies_to: SchedulingKernel.validateBusinessHours
    trigger: A time range has end time equal to or before start time
    logic: >
      IF end_time <= start_time THEN return { valid: false, reason: 'INVALID_RANGE' }.
      Zero-duration ranges (start == end) are invalid.
    violation_behaviour: Return INVALID_RANGE error; do not proceed with overlap or availability checks.
    source: FR3.2, Q8, Q11(d)
  - id: BR3.3
    category: calculation
    applies_to: SchedulingKernel.checkOverlap
    trigger: Two time ranges are compared for overlap
    logic: >
      Overlap exists IF start_a < end_b AND start_b < end_a (end-exclusive semantics).
      Adjacent bookings are allowed: a booking ending at 10:00 does not overlap
      one starting at 10:00.
    violation_behaviour: Return the conflicting booking as a Conflict object.
    source: FR3.5, FR3.6, Q3
  - id: BR3.4
    category: calculation
    applies_to: SchedulingKernel.checkOverlap
    trigger: Overlap detection runs against existing bookings
    logic: >
      Operate at minute precision (FR3.2 arbitrary minute precision).
      All time inputs are normalized to UTC before comparison (FR3.3).
    violation_behaviour: N/A — precision and normalization are inherent to the calculation.
    source: FR3.2, FR3.3, Q4, Q9
  - id: BR3.5
    category: constraint
    applies_to: SchedulingKernel.checkOverlap
    trigger: Concurrent booking requests target the same room/time
    logic: >
      The SchedulingKernel performs application-level overlap detection using
      existing bookings passed as parameters. The database exclusion constraint
      on (room_id, tsrange) serves as the backstop.
    violation_behaviour: Return Conflict object describing the overlapping booking.
    source: FR3.5, Q5
  - id: BR3.6
    category: calculation
    applies_to: SchedulingKernel.computeAvailability
    trigger: Availability query for a set of rooms and time range
    logic: >
      For each room, call checkOverlap against existing bookings for that room
      and time range. Return RoomAvailability[] with available: true/false per
      room. Include conflictingBooking details for unavailable rooms.
    violation_behaviour: N/A — returns availability results per room.
    source: FR4.1, FR4.2, Q6
  - id: BR3.7
    category: policy
    applies_to: SchedulingKernel.computeAvailability
    trigger: A room is unavailable for the requested time range
    logic: >
      Suggest up to 3 nearest available alternative time slots for the same
      room, or other rooms at the same time when no same-room alternatives exist.
    violation_behaviour: N/A — suggestions are optional guidance, not blocking.
    source: US4.5, Q7
  - id: BR3.8
    category: constraint
    applies_to: SchedulingKernel (all functions)
    trigger: Any scheduling function is invoked
    logic: >
      Pure function — no side effects, no DB calls, no external dependencies.
      All data (room IDs, time ranges, existing bookings, business hours config)
      is passed as parameters. No runtime dependency on other components.
    violation_behaviour: N/A — architectural constraint, enforced at build time.
    source: Q10, unit-of-work constraints
  - id: BR3.9
    category: constraint
    applies_to: SchedulingKernel.checkOverlap, computeAvailability
    trigger: A booking spans midnight or covers multiple days
    logic: >
      Reject or define a policy for multi-day bookings. The kernel does not
      implicitly support bookings that cross midnight; each such case must be
      explicitly handled by the caller or rejected.
    violation_behaviour: Reject with appropriate error, or apply defined multi-day policy.
    source: Q11(a)
  - id: BR3.10
    category: constraint
    applies_to: SchedulingKernel.validateBusinessHours
    trigger: A booking duration is outside configured min/max bounds
    logic: >
      Enforce maximum and minimum booking duration limits. Bookings shorter than
      the minimum or longer than the maximum are rejected.
    violation_behaviour: Reject with duration violation error.
    source: Q11(b)
  - id: BR3.11
    category: constraint
    applies_to: SchedulingKernel.validateBusinessHours, checkOverlap
    trigger: A booking time range is in the past
    logic: >
      Reject bookings with start times in the past. Only future or current
      time ranges are valid for booking creation and availability queries.
    violation_behaviour: Reject with past-booking error.
    source: Q11(c)
  - id: BR3.12
    category: boundary
    applies_to: SchedulingKernel.validateBusinessHours
    trigger: A booking starts exactly at business hours close
    logic: >
      17:59–18:00 is valid (within business hours, end-exclusive).
      18:00–18:01 is invalid (starts after business hours close).
    violation_behaviour: Accept 17:59–18:00; reject 18:00–18:01 with OUTSIDE_HOURS.
    source: Q11(e), Q2, Q3
```

## Rules Summary

| ID | Category | Applies To | Statement |
|----|----------|------------|-----------|
| BR3.1 | constraint | validateBusinessHours | Reject any range partially outside business hours; 17:59–18:00 valid, 18:00–18:01 invalid |
| BR3.2 | validation | validateBusinessHours | Zero-duration or inverted ranges → INVALID_RANGE |
| BR3.3 | calculation | checkOverlap | End-exclusive overlap; adjacent bookings allowed |
| BR3.4 | calculation | checkOverlap | Minute precision; UTC normalization |
| BR3.5 | constraint | checkOverlap | Application-level check with DB exclusion constraint as backstop |
| BR3.6 | calculation | computeAvailability | Per-room available boolean + conflicting booking details |
| BR3.7 | policy | computeAvailability | Suggest up to 3 nearest alternatives for unavailable rooms |
| BR3.8 | constraint | all functions | Pure, dependency-free, all data passed as parameters |
| BR3.9 | constraint | checkOverlap, computeAvailability | Multi-day/midnight bookings — reject or define policy |
| BR3.10 | constraint | validateBusinessHours | Enforce min/max booking duration |
| BR3.11 | constraint | validateBusinessHours, checkOverlap | Reject past bookings |
| BR3.12 | boundary | validateBusiness Hours | Business hours boundary: 17:59–18:00 valid, 18:00–18:01 invalid |
