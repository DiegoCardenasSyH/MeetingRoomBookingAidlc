# Functional Specification — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: Unit-of-work, component catalogue (SchedulingKernel), requirements (FR3.x, FR4.x), user answers to functional design questions Q1–Q11
> **Stories implemented**: US3.1, US3.2, US4.1, US4.5, US5.1 (U3 provides pure logic; U4 builds the endpoints)

## Overview

SchedulingKernel is a pure scheduling logic library consumed at build time by BookingUnit and AvailabilityComponent. It owns no persistent entities and performs no I/O. All functions are pure: inputs are passed as parameters, outputs are returned as values.

The specification below is the source of truth for the scheduling workflows and state machines. `entities.md` (data shape) and `rules.md` (decision logic) do not capture ordered behavior or transitions; this file does.

## Workflows

### WF-1: checkOverlap

**Purpose**: Determine whether a proposed time range for a room overlaps any existing booking.

**Inputs**:
- `roomId: string`
- `start: datetime` (UTC)
- `end: datetime` (UTC)
- `existingBookings: Booking[]` (each with bookingId, roomId, startTime, endTime, status)

**Steps**:
1. Normalize `start` and `end` to UTC (BR3.4, Q9).
2. Validate `start < end`; if not, return `{ valid: false, reason: 'INVALID_RANGE' }` via validateBusinessHours (BR3.2, Q8, Q11(d)).
3. Validate business hours: if any part of [start, end) falls outside configured business hours, return `{ valid: false, reason: 'OUTSIDE_HOURS' }` (BR3.1, BR3.12, Q1, Q2, Q11(e)).
4. For each existing booking in `existingBookings` for the same `roomId`:
   - Apply end-exclusive overlap test: overlap exists IF `start < booking.endTime AND booking.startTime < end` (BR3.3, Q3).
   - Operate at minute precision (BR3.4, Q4).
5. If any overlap found, return `Conflict` with the conflicting booking's details (bookingId, roomId, startTime, endTime).
6. If no overlap, return `null`.

**Output**: `Conflict | null`

**State transitions**:
- `InputReceived` → `Validated` (after UTC normalization + range validation)
- `Validated` → `BusinessHoursChecked` (after business hours validation)
- `BusinessHoursChecked` → `OverlapChecked` (after comparing against existing bookings)
- `OverlapChecked` → `ConflictFound` (if overlap detected)
- `OverlapChecked` → `NoConflict` (if no overlap)

### WF-2: computeAvailability

**Purpose**: Compute free/busy availability for a set of rooms over a time range.

**Inputs**:
- `roomIds: string[]`
- `start: datetime` (UTC)
- `end: datetime` (UTC)
- `existingBookings: Booking[]`
- `businessHoursConfig: BusinessHoursConfig`

**Steps**:
1. Validate `start` and `end` via validateBusinessHours (WF-1 steps 1–3). If invalid, propagate the error.
2. For each `roomId` in `roomIds`:
   a. Call `checkOverlap(roomId, start, end, existingBookings)`.
   b. If `Conflict` returned, set `available: false` and include the `Conflict` as `conflictingBooking` (BR3.6, Q6).
   c. If `null` returned, set `available: true` and omit `conflictingBooking`.
   d. If unavailable, compute up to 3 nearest available alternative slots (BR3.7, Q7).
3. Aggregate results into `RoomAvailability[]`.

**Output**: `RoomAvailability[]`

**State transitions**:
- `InputReceived` → `Validated` (after business hours validation)
- `Validated` → `PerRoomChecked` (after iterating all rooms)
- `PerRoomChecked` → `AlternativesComputed` (after computing alternatives for unavailable rooms)
- `AlternativesComputed` → `ResultsReturned`

### WF-3: validateBusinessHours

**Purpose**: Validate that a time range falls within configured business hours and is a valid range.

**Inputs**:
- `start: datetime` (UTC)
- `end: datetime` (UTC)
- `config: BusinessHoursConfig`

**Steps**:
1. Normalize `start` and `end` to UTC (BR3.4, Q9).
2. If `end <= start`, return `{ valid: false, reason: 'INVALID_RANGE' }` (BR3.2, Q8, Q11(d)).
3. If booking is in the past (start < now), reject (BR3.11, Q11(c)).
4. Check booking duration against min/max bounds (BR3.10, Q11(b)).
5. Check if any part of [start, end) falls outside business hours per config (BR3.1, Q1, Q2).
6. Apply boundary rule: 17:59–18:00 valid; 18:00–18:01 invalid (BR3.12, Q11(e)).
7. If all checks pass, return `{ valid: true }`.

**Output**: `ValidationResult`

**State transitions**:
- `InputReceived` → `Normalized` (after UTC conversion)
- `Normalized` → `RangeValidated` (after start < end check)
- `RangeValidated` → `PastChecked` (after past-booking rejection)
- `PastChecked` → `DurationChecked` (after min/max duration check)
- `DurationChecked` → `HoursChecked` (after business hours check)
- `HoursChecked` → `Valid` or `Invalid` (final decision)

## State Machines

### ValidationResult State Machine

```
[Initial] --(input received)--> [Normalizing]
[Normalizing] --(UTC conversion done)--> [Validating Range]
[Validating Range] --(start < end)--> [Checking Past]
[Validating Range] --(start >= end)--> [Invalid: INVALID_RANGE]
[Checking Past] --(future or now)--> [Checking Duration]
[Checking Past] --(past)--> [Invalid: Past Booking]
[Checking Duration] --(within min/max)--> [Checking Hours]
[Checking Duration] --(outside min/max)--> [Invalid: Duration]
[Checking Hours] --(within hours)--> [Valid]
[Checking Hours] --(outside hours)--> [Invalid: OUTSIDE_HOURS]
```

### Overlap Check State Machine

```
[Initial] --(input received)--> [Normalizing]
[Normalizing] --(UTC conversion done)--> [Validating Range]
[Validating Range] --(valid range)--> [Checking Business Hours]
[Validating Range] --(invalid range)--> [Invalid: INVALID_RANGE]
[Checking Business Hours] --(within hours)--> [Checking Overlap]
[Checking Business Hours] --(outside hours)--> [Invalid: OUTSIDE_HOURS]
[Checking Overlap] --(overlap found)--> [ConflictFound]
[Checking Overlap] --(no overlap)--> [NoConflict]
```

### Availability State Machine

```
[Initial] --(input received)--> [Validating]
[Validating] --(valid)--> [PerRoomCheck]
[Validating] --(invalid)--> [ErrorReturned]
[PerRoomCheck] --(room available)--> [RoomAvailable]
[PerRoomCheck] --(room unavailable)--> [RoomUnavailable: include Conflict]
[RoomUnavailable] --(alternatives computed)--> [AlternativesReady]
[AlternativesReady] --> [AllRoomsProcessed]
[AllRoomsProcessed] --> [ResultsReturned]
```

## Derived Views

### Entity-Relationship Diagram (derived from entities.md)

```mermaid
graph TD
    SchedulingKernel[SchedulingKernel<br/>pure library, no entities]
    Conflict[Conflict<br/>value object]
    RoomAvailability[RoomAvailability<br/>value object]
    ValidationResult[ValidationResult<br/>value object]
    BusinessHoursConfig[BusinessHoursConfig<br/>from ConfigComponent]
    Booking[Booking<br/>owned by BookingComponent]
    Room[Room<br/>owned by RoomComponent]

    SchedulingKernel -->|produces| Conflict
    SchedulingKernel -->|produces| RoomAvailability
    SchedulingKernel -->|produces| ValidationResult
    SchedulingKernel -.->|reads| BusinessHoursConfig
    SchedulingKernel -.->|reads| Booking
    SchedulingKernel -.->|reads| Room
```

### Rules Summary (derived from rules.md)

| Rule | Statement |
|------|-----------|
| BR3.1 | Reject any range partially outside business hours; 17:59–18:00 valid, 18:00–18:01 invalid |
| BR3.2 | Zero-duration or inverted ranges → INVALID_RANGE |
| BR3.3 | End-exclusive overlap; adjacent bookings allowed |
| BR3.4 | Minute precision; UTC normalization |
| BR3.5 | Application-level overlap check with DB exclusion constraint as backstop |
| BR3.6 | Per-room available boolean + conflicting booking details |
| BR3.7 | Suggest up to 3 nearest alternatives for unavailable rooms |
| BR3.8 | Pure, dependency-free, all data passed as parameters |
| BR3.9 | Multi-day/midnight bookings — reject or define policy |
| BR3.10 | Enforce min/max booking duration |
| BR3.11 | Reject past bookings |
| BR3.12 | Business hours boundary: 17:59–18:00 valid, 18:00–18:01 invalid |
