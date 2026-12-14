# NFR Requirements Questions — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: NFR Requirements stage, functional-design artifacts (spec + rules), requirements.md (NFR1.x–NFR4.x), contract-summary.md

## Performance

**Q1.** NFR1.1 states availability query p95 < 200ms for 100 rooms. Since u3-scheduling is a pure library consumed at build time (no runtime I/O), does this latency target apply to U3's `checkOverlap`/`computeAvailability` functions directly, or only to the U4 endpoint that calls them?

[Answer]: Applies to U4 endpoint (U3 functions are pure, no I/O)
[Answer]: Applies to U3 functions directly (sub-millisecond pure computation)
[Answer]: Other — describe what you want instead

**Q2.** NFR1.2 states booking creation p95 < 500ms including overlap check. What is the acceptable latency budget for U3's `checkOverlap` function within that 500ms total?

[Answer]: < 5ms for pure overlap computation
[Answer]: < 10ms for pure overlap computation
[Answer]: < 50ms for pure overlap computation
[Answer]: Other — describe what you want instead

**Q3.** NFR1.3 states support for 50 concurrent users. Since u3-scheduling has no runtime (library), does this concurrency target impose any constraints on U3's pure functions (e.g., reentrancy, thread safety)?

[Answer]: Yes — U3 functions must be reentrant and thread-safe
[Answer]: No — concurrency is handled by U4/U1 at runtime
[Answer]: Other — describe what you want instead

## Security

**Q4.** NFR2.1 requires all API endpoints require authentication. Since u3-scheduling is called by U4 at build time, does U3 need any internal security validation (e.g., validating that callers are authenticated), or is that entirely U4's responsibility?

[Answer]: U4 handles all auth; U3 receives already-validated inputs
[Answer]: U3 should validate caller identity as a parameter
[Answer]: Other — describe what you want instead

**Q5.** NFR2.6 requires parameterized queries / ORM only. Since u3-scheduling makes no DB calls (pure functions), does this NFR apply to U3 at all, or only to U4's persistence layer?

[Answer]: N/A — U3 makes no DB queries; NFR2.6 applies to U4 only
[Answer]: U3 must document that it accepts pre-sanitized inputs only
[Answer]: Other — describe what you want instead

## Scalability

**Q6.** Given u3-scheduling is a library linked at build time with no runtime scaling needs, are there any scalability targets for U3 (e.g., number of rooms/bookings it can process per call, memory footprint)?

[Answer]: No specific scalability targets for U3 (pure function, caller-controlled)
[Answer]: Yes — specify max rooms/bookings per availability computation
[Answer]: Other — describe what you want instead

## Reliability

**Q7.** NFR3.1 requires zero data loss on system restart. Since u3-scheduling has no persistence, does this NFR impose any requirements on U3, or is it entirely U4/U5's responsibility?

[Answer]: N/A — U3 is stateless; reliability is U4/U5's responsibility
[Answer]: U3 must be deterministic (same inputs → same outputs) for reliability
[Answer]: Other — describe what you want instead

**Q8.** NFR3.2 requires DB unique constraint enforces overlap prevention. Since U3 does application-level overlap check (per your Q5 answer), should U3's `checkOverlap` be considered a first line of defense with the DB constraint as backstop, or should U3 defer entirely to the DB?

[Answer]: U3 is first line of defense; DB constraint is backstop
[Answer]: U3 defers entirely to DB constraint
[Answer]: Other — describe what you want instead

## Observability

**Q9.** NFR2.4 requires audit logging on all booking actions. Since u3-scheduling makes no calls to AuditComponent (it's called by U4 which logs), does U3 need any observability output (e.g., logging overlap decisions), or is all observability handled by U4?

[Answer]: U4 handles all observability; U3 is silent
[Answer]: U3 should return overlap/validation metadata for U4 to log
[Answer]: Other — describe what you want instead

**Q10.** Should u3-scheduling expose any metrics (e.g., overlap check count, availability computation count) for monitoring, or is all metrics collection done at the U4 endpoint level?

[Answer]: No U3-specific metrics; U4 endpoint metrics only
[Answer]: Yes — U3 should return computation metadata for metrics
[Answer]: Other — describe what you want instead

## Tech Stack

**Q11.** Since u3-scheduling is a pure library with no runtime dependencies (per Q10 answer in Functional Design), what language/runtime constraints apply to it? Must it match U4's tech stack, or can it be implemented independently?

[Answer]: Must match U4's tech stack (monolith build-time link)
[Answer]: Can be implemented independently (separate package/module)
[Answer]: Other — describe what you want instead

## Business Scenarios

**Q12.** Are there any NFR edge cases for u3-scheduling beyond those above (e.g., very large booking lists passed to checkOverlap, extreme time ranges, timezone edge cases)?

[Answer]: No additional NFR edge cases
[Answer]: Yes — specify the edge cases
[Answer]: Other — describe what you want instead

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: