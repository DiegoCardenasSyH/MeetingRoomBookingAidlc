# NFR Design Questions — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: NFR Design stage. Because the unit kind is `library`, the performance/scalability/reliability/observability design artifacts do not apply to this Unit; the design artifacts are `security-design.md` and `logical-components.md` (+ traceability). Questions below cover the genuine design gaps for those two artifacts.

## Q1. [architecture] Internal module decomposition of SchedulingKernel

The kernel exposes 3 public functions (Contract 3: `checkOverlap`, `computeAvailability`, `validateBusinessHours`). For `logical-components.md`: should the library be ONE module (single `SchedulingKernel` file exporting the 3 functions), or split internally into cohesive modules behind one public facade (e.g., `validation` (business-hours/range rules), `overlap` (comparison logic), `availability` (per-room aggregation + alternatives))?

- A. Single module — 3 functions are small; one file keeps the build-time link simplest
- B. Split into validation / overlap / availability modules behind one public facade — clearer ownership per rule group (BR3.1–BR3.12), easier TDD per module
- C. Split, but also export the sub-modules publicly for direct testing
- X. Other (please specify)

[Answer]: A. A. Single module — 3 functions are small; one file keeps the build-time link simplest

## Q2. [architecture] Error result shape for deterministic rejections

NFR2.7.1 requires null/malformed inputs and rule violations to return deterministic error results, never thrown exceptions. What result shape should the kernel standardize on?

- A. Discriminated union per function, as Contract 3 already sketches (`ValidationResult = { valid: true } | { valid: false; reason: ... }`), extended with a shared `KernelError` reason set for malformed input (e.g., `MALFORMED_INPUT`)
- B. Single generic `Result<T, KernelError>` envelope wrapped around every return value, uniform across all 3 functions
- C. Throw typed exceptions for malformed input, return union results only for domain rule outcomes (exception boundary at the caller)
- X. Other (please specify)

[Answer]: B. B. Single generic `Result<T, KernelError>` envelope wrapped around every return value, uniform across all 3 functions

## Q3. [architecture] DST-transition handling inside business-hours checks

Q12(c) requires DST/offset transitions in the organization's timezone to be handled and tested. How should `validateBusinessHours` evaluate a range whose wall-clock interpretation shifts across a DST transition?

- A. Evaluate purely on UTC instants: convert the business-hours window (from `BusinessHoursConfig`) to UTC per calendar day using the config's IANA timezone; a range spanning a transition is checked against the correct window on each side
- B. Reject ranges that span a DST transition outright (deterministic `DST_TRANSITION` reason), keeping the kernel's calendar logic minimal
- C. Evaluate on wall-clock time in the config timezone (no UTC conversion for the hours check), leaving UTC normalization only for overlap comparison
- X. Other (please specify)

[Answer]: A. A. Evaluate purely on UTC instants: convert the business-hours window (from `BusinessHoursConfig`) to UTC per calendar day using the config's IANA timezone; a range spanning a transition is checked against the correct window on each side

## Q4. [performance] Pinning the < 5 ms overlap-check budget for tests

NFR1.2.1 sets a < 5 ms budget for `checkOverlap`, but review finding R-03 flagged that "realistic inputs" is unbounded. How should the testable input size be pinned?

- A. Fix it now: < 5 ms for `checkOverlap` with n = 1,000 caller-filtered bookings (≈10× the pilot's ~100 rooms × typical bookings); the O(n) clause keeps the budget honest at other sizes
- B. Defer to Code Generation: the plan for U3 fixes n when the test harness exists; the design records only the budget and the O(n) requirement
- C. Set a lower pilot-scale bound now (n = 100) and treat anything above as out of contract for v1
- X. Other (please specify)

[Answer]: A. A. Fix it now: < 5 ms for `checkOverlap` with n = 1,000 caller-filtered bookings (≈10× the pilot's ~100 rooms × typical bookings); the O(n) clause keeps the budget honest at other sizes

## Q5. [architecture] Caller-filtering helper: export or not

Q12(a) requires the caller to filter `existingBookings` by room and coarse time window before invoking (the kernel is O(n) over what it is given). Should the kernel export a pure filtering helper (e.g., `filterBookingsForWindow(roomId, start, end, bookings)`) so U4 doesn't reimplement it?

- A. Yes — export it as a 4th public function in `SchedulingKernelV1`; it is pure, testable, and removes a duplication risk in U4
- B. No — keep the published surface exactly Contract 3's 3 functions; filtering is U4's responsibility (a helper would expand the contract surface mid-flight)
- C. Export it, but as a separate non-versioned utility export alongside `SchedulingKernelV1` (not part of the pinned contract)
- X. Other (please specify)

[Answer]: A. A. Yes — export it as a 4th public function in `SchedulingKernelV1`; it is pure, testable, and removes a duplication risk in U4

## Q6. [architecture] Alternatives-suggestion algorithm shape (BR3.7)

`computeAvailability` must suggest up to 3 nearest available alternative slots for unavailable rooms. What algorithm shape should the design commit to?

- A. Forward slot scan: probe successive candidate windows (duration-sized steps) from the requested end until 3 free slots are found, bounded by a max horizon (e.g., end of business day)
- B. Interval arithmetic: subtract existing bookings from the day's business-hours window to get free intervals, then pick the 3 nearest starts
- C. Leave the algorithm as an implementation detail of Code Generation; the design only fixes the contract (≤ 3 suggestions, nearest-first) and its test cases
- X. Other (please specify)

[Answer]: B. B. Interval arithmetic: subtract existing bookings from the day's business-hours window to get free intervals, then pick the 3 nearest starts

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
