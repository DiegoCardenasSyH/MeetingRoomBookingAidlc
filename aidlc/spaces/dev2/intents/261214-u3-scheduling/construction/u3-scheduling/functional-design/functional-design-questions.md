# Functional Design Questions — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: Unit-of-work, component catalogue (SchedulingKernel), requirements (FR3.x, FR4.x), contract-design (Contract 3)

## Business Hours Configuration

**Q1.** Business hours default: the requirements state Mon-Fri 08:00–18:00 in the organization's configured timezone (R-02). Should `validateBusinessHours` use this exact default, or should the configurable start/end days and times be specified now?

[Answer]: Use Mon-Fri 08:00–18:00 default, configurable later
[Answer]: Specify custom business hours now (provide days, start time, end time, timezone)
[Answer]: Other — describe what you want instead

**Q2.** For business hours validation, when a time range falls partially outside business hours (e.g., 17:30–18:30 when hours end at 18:00), should the system reject the entire range, or accept only the in-hours portion?

[Answer]: Reject the entire range if any part falls outside business hours
[Answer]: Accept the range if any part falls within business hours
[Answer]: Other — describe what you want instead

## Overlap Detection

**Q3.** Adjacent bookings: FR3.6 states adjacent bookings are allowed (end time is exclusive — a booking ending at 10:00 does not overlap one starting at 10:00). Confirm this end-exclusive semantics for overlap detection, or specify an alternative.

[Answer]: End-exclusive (10:00 end ≠ 10:00 start overlap)
[Answer]: End-inclusive (10:00 end overlaps 10:00 start)
[Answer]: Other — describe what you want instead

**Q4.** For overlap detection precision, FR3.2 specifies arbitrary minute precision. Should overlap checks operate at minute precision, or at a coarser granularity (e.g., 15-minute or 30-minute slots)?

[Answer]: Minute precision
[Answer]: 15-minute slot precision
[Answer]: 30-minute slot precision
[Answer]: Other — describe what you want instead

**Q5.** When concurrent booking requests target the same room/time, should `checkOverlap` detect and report the conflict at the application level, or rely solely on the database exclusion constraint as the single source of truth?

[Answer]: Application-level overlap check via SchedulingKernel (with DB constraint as backstop)
[Answer]: Rely solely on the database exclusion constraint
[Answer]: Other — describe what you want instead

## Availability Computation

**Q6.** For `computeAvailability`, should the response include conflicting booking details (booking ID, time range) for unavailable rooms, or only a boolean `available: true/false`?

[Answer]: Include conflicting booking details for unavailable rooms
[Answer]: Boolean available/unavailable only
[Answer]: Other — describe what you want instead

**Q7.** Should `computeAvailability` suggest alternative nearby time slots when a room is unavailable (as in US4.5), or only report availability without suggestions?

[Answer]: Suggest up to 3 nearest available alternatives
[Answer]: Report availability only, no suggestions
[Answer]: Other — describe what you want instead

## Error Handling

**Q8.** When a time range is invalid (e.g., end time before start time), should `validateBusinessHours` return a specific `INVALID_RANGE` error, or should invalid ranges be treated as outside business hours?

[Answer]: Return `INVALID_RANGE` as a distinct validation error
[Answer]: Treat invalid ranges as outside business hours (`OUTSIDE_HOURS`)
[Answer]: Other — describe what you want instead

**Q9.** For timezone handling, should all times be normalized to UTC before overlap/business-hours checks (per FR3.3), or should the kernel accept timezone-aware inputs and convert internally?

[Answer]: Normalize all inputs to UTC before checks
[Answer]: Accept timezone-aware inputs, convert internally
[Answer]: Other — describe what you want instead

## Integration

**Q10.** SchedulingKernel is a pure function library consumed by BookingUnit (build-time link) and AvailabilityComponent. Should it remain dependency-free (no DB calls, all data passed as parameters), or should it have any external dependencies (e.g., for fetching existing bookings)?

[Answer]: Remain purely dependency-free (all data passed as parameters)
[Answer]: Allow limited dependencies (e.g., config lookup)
[Answer]: Other — describe what you want instead

## Business Scenarios

**Q11.** For the happy-path booking scenario (auth → availability → book → cancel), are there any scheduling-specific edge cases the kernel should explicitly handle beyond overlap and business hours (e.g., very long bookings, same-day bookings, back-to-back bookings)?

[Answer]: No additional edge cases needed
[Answer]: Yes — specify the edge cases
[Answer]: Other — describe what you want instead