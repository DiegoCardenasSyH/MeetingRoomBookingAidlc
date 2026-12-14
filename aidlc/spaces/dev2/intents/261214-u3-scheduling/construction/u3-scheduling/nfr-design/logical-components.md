# Logical Components — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: NFR Design stage, ARTIFACT-ONLY mode. Derived from the answered questions file (`nfr-design-questions.md`), the unit's NFR requirements (`security-requirements.md`), tech stack decisions (`tech-stack-decisions.md`), the functional spec (`functional-spec.md`), and `contract-summary.md` (Contract 3). Bridges the NFR design decisions with Infrastructure Design by giving the component-level view of where those decisions apply.

## Sources

- [desc] Initial description: Build u3-scheduling for workshop-facilitar-la-re, from what the lead approved
- [scope] Workflow-selected scope: workshop
- [Q1] Single module: one `SchedulingKernel` file exporting the public surface; no internal sub-module split.
- [Q5] `filterBookingsForWindow(roomId, start, end, bookings)` exported as a 4th public function in `SchedulingKernelV1`.
- [Q6] Alternatives algorithm: interval arithmetic over the day's business-hours window.

## Component Inventory

The unit kind is `library`: there is no deployable service here. The component view is one in-process library module linked at build time into the monolith (Contract 3, tech-stack-decisions TS1/TS4).

| Component | Kind | Responsibility | Public surface | Notes |
|-----------|------|----------------|----------------|-------|
| `SchedulingKernel` (single module) | library module | Pure scheduling logic: range/business-hours validation, overlap detection, availability computation, alternatives suggestion, caller-side filtering | `SchedulingKernelV1`: `checkOverlap`, `computeAvailability`, `validateBusinessHours`, `filterBookingsForWindow` | One file per [Q1]; versioned as `SchedulingKernelV1`, semver (TS4) |
| `Result` envelope + `KernelError` codes | type (in-module) | Uniform error shape for all four functions | Exported types | Per [Q2]; closed reason-code set (security-design SD2) |

Internal (non-exported) responsibilities, all inside the one module:

- **Validation** — boundary checks on every parameter before computation (security-design SD1), range/duration/past checks (functional-spec WF-3).
- **Overlap comparison** — end-exclusive, minute-precision, UTC-instant comparison (WF-1, BR3.3, BR3.4).
- **Availability aggregation** — per-room availability with conflict details (WF-2, BR3.6).
- **Alternatives** — interval arithmetic: subtract confirmed bookings from the day's business-hours window, pick the ≤ 3 nearest starts (BR3.7, [Q6]).
- **Business-hours interpretation** — convert the `BusinessHoursConfig` window to UTC per calendar day via the config's IANA timezone (security-design SD5, [Q3]).

## Boundaries and Interactions

```
+--------------------------------------------------------------
| BookingUnit (U4)  -- in-process, build-time link (Contract 3)
|   |
|   v
| +---------------------------------------------+
| | SchedulingKernel (u3-scheduling, library)   |
| |  checkOverlap / computeAvailability /       |
| |  validateBusinessHours /                    |
| |  filterBookingsForWindow                    |
| +---------------------------------------------+
|      reads (as parameters, no runtime link):
|      Booking[], BusinessHoursConfig
+--------------------------------------------------------------
```

<!-- Text fallback: BookingUnit calls the SchedulingKernel library in-process via the build-time link; the kernel receives Booking and BusinessHoursConfig purely as parameters and returns Result/Conflict/RoomAvailability values. No runtime dependency on any other component. -->

- **Consumed types** (`Booking`, `BusinessHoursConfig`) arrive as parameters from U4 (Contract 3, BR3.8). There is no runtime call from U3 to AuthUnit, RoomUnit, or AuditUnit (security-design SD6).
- **Consumers**: BookingUnit (U4) and AvailabilityComponent. Consumers pin `SchedulingKernelV1` by major version (TS4).

## Failure Domains and Blast Radius

| Concern | Assessment |
|---------|------------|
| Failure domain | The kernel cannot fail at runtime in the infrastructure sense: it performs no I/O and holds no state. The only failure mode is a rejected input (`Result.err`) or a logic defect. |
| Blast radius of a defect | Every booking creation and availability query in U4 (the kernel is on U4's hot path for both). A wrong overlap answer directly risks double-booking — mitigated by U4's DB exclusion constraint as backstop (NFR3.2.1). |
| Shared resources | None: no module-level mutable state, no connection pools, no caches (TS2, TS6). All functions are reentrant and safe for concurrent use. |
| Isolation strategy | Isolation is by purity, not by process: the build-time link and zero dependencies (TS2) keep the kernel's behaviour fully determined by its parameters and fully testable in isolation with plain function calls. |
| Deployment topology note | U3 ships as source within the monolith build owned by U4's Code Generation plan; it is not an independently deployed artifact (tech-stack-decisions: Deferred Choices). |

## Component Applicability of the NFR Design Artifacts

Because the unit kind is `library`, only two of the stage's design artifacts carry content for U3: this component inventory and `security-design.md`. The performance, scalability, reliability, and observability concerns that do reach U3 are recorded inside those two artifacts (the < 5 ms / n = 1,000 budget per [Q4] is a testable property of `checkOverlap` recorded in security-design and the traceability file; determinism NFR3.1.1 and the first-line-of-defense rule NFR3.2.1 live in `security-design.md`).

## Assumptions & Open Questions

None.
