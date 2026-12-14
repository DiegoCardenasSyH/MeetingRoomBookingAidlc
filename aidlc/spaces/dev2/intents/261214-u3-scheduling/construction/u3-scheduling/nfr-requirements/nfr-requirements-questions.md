# NFR Requirements Questions — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: NFR Requirements stage, functional-design artifacts (spec + rules), requirements.md (NFR1.x–NFR4.x), contract-summary.md

## Performance

**Q1.** NFR1.1 states availability query p95 < 200ms for 100 rooms. Since u3-scheduling is a pure library consumed at build time (no runtime I/O), does this latency target apply to U3's `checkOverlap`/`computeAvailability` functions directly, or only to the U4 endpoint that calls them?

[Answer]: Applies to U4 endpoint (U3 functions are pure, no I/O)

**Q2.** NFR1.2 states booking creation p95 < 500ms including overlap check. What is the acceptable latency budget for U3's `checkOverlap` function within that 500ms total?

[Answer]: < 5ms for pure overlap computation

**Q3.** NFR1.3 states support for 50 concurrent users. Since u3-scheduling has no runtime (library), does this concurrency target impose any constraints on U3's pure functions (e.g., reentrancy, thread safety)?

[Answer]: Yes — U3 functions must be reentrant and thread-safe

## Security

**Q4.** NFR2.1 requires all API endpoints require authentication. Since u3-scheduling is called by U4 at build time, does U3 need any internal security validation (e.g., validating that callers are authenticated), or is that entirely U4's responsibility?

[Answer]: U4 handles all auth; U3 receives already-validated inputs

**Q5.** NFR2.6 requires parameterized queries / ORM only. Since u3-scheduling makes no DB calls (pure functions), does this NFR apply to U3 at all, or only to U4's persistence layer?

[Answer]: N/A — U3 makes no DB queries; NFR2.6 applies to U4 only

## Scalability

**Q6.** Given u3-scheduling is a library linked at build time with no runtime scaling needs, are there any scalability targets for U3 (e.g., number of rooms/bookings it can process per call, memory footprint)?

[Answer]: No specific scalability targets for U3 (pure function, caller-controlled)

## Reliability

**Q7.** NFR3.1 requires zero data loss on system restart. Since u3-scheduling has no persistence, does this NFR impose any requirements on U3, or is it entirely U4/U5's responsibility?

[Answer]: U3 must be deterministic (same inputs → same outputs) for reliability

**Q8.** NFR3.2 requires DB unique constraint enforces overlap prevention. Since U3 does application-level overlap check (per your Q5 answer), should U3's `checkOverlap` be considered a first line of defense with the DB constraint as backstop, or should U3 defer entirely to the DB?

[Answer]: U3 is first line of defense; DB constraint is backstop

## Observability

**Q9.** NFR2.4 requires audit logging on all booking actions. Since u3-scheduling makes no calls to AuditComponent (it's called by U4 which logs), does U3 need any observability output (e.g., logging overlap decisions), or is all observability handled by U4?

[Answer]: U3 should return overlap/validation metadata for U4 to log

**Q10.** Should u3-scheduling expose any metrics (e.g., overlap check count, availability computation count) for monitoring, or is all metrics collection done at the U4 endpoint level?

[Answer]: No U3-specific metrics; U4 endpoint metrics only

## Tech Stack

**Q11.** Since u3-scheduling is a pure library with no runtime dependencies (per Q10 answer in Functional Design), what language/runtime constraints apply to it? Must it match U4's tech stack, or can it be implemented independently?

[Answer]: Must match U4's tech stack (monolith build-time link)

## Business Scenarios

**Q12.** Are there any NFR edge cases for u3-scheduling beyond those above (e.g., very large booking lists passed to checkOverlap, extreme time ranges, timezone edge cases)?

[Answer]: Yes — (a) very large lists of existing reservations (define O(n) behavior and document that the caller must filter by time window before invoking), (b) extreme ranges (very distant years, durations spanning decades → reject or constrain), (c) DST and offset changes within the organization's time zone (UTC normalization is already covered in FD Q9, but ensure transitions are tested), (d) dates in the past and ranges where start == end, (e) null/malformed inputs → result in a deterministic error rather than an unhandled exception, (f) integer overflow in duration calculations

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct