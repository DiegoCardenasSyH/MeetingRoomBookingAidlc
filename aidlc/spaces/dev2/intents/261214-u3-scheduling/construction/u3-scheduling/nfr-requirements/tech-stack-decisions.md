# Tech Stack Decisions — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: NFR Requirements stage, ARTIFACT-ONLY mode. Derived from the answered questions file (`nfr-requirements-questions.md`), functional design (spec + rules), `requirements.md` (CON8, NFR1.x), and `contract-summary.md` (Contract 3: SchedulingKernelV1, TypeScript interfaces).

## Context

The unit-of-work defines u3-scheduling as a pure scheduling logic library consumed at build time by BookingUnit (U4) and AvailabilityComponent. Contract 3 fixes the public surface as `SchedulingKernelV1` with three pure functions (`checkOverlap`, `computeAvailability`, `validateBusinessHours`). CON8 deferred the project-wide tech stack to Contract Design; the contract summary's interface definitions are authored in TypeScript, and Q11 of this stage's questions fixes the constraint for U3.

## Decisions

| # | Decision | Choice | Rationale | Alternatives considered |
|----|----------|--------|-----------|------------------------|
| TS1 | Language / runtime | **TypeScript**, matching U4's (BookingUnit's) stack exactly; compiled and linked at build time into the monolith. | Q11: "Must match U4's tech stack (monolith build-time link)". A mismatched language would force an IPC or FFI boundary, violating BR3.8 (pure, no runtime dependency on other components) and the Contract 3 build-time link mechanism. Contract 3's interfaces are already authored as TypeScript (`SchedulingKernelV1.ts`), so sharing the language lets U3 implement the contract types directly with no binding layer. | Standalone Rust/WASM kernel (rejected: adds a runtime bridge the monolith does not need); JavaScript without types (rejected: loses compile-time checking of the Contract 3 value objects: `Conflict`, `RoomAvailability`, `ValidationResult`). |
| TS2 | Runtime dependencies | **Zero runtime dependencies.** No date library, no validation framework, no logging package. | BR3.8: pure functions, all data passed as parameters, no external dependencies. Q6/Q10 confirmed no metrics, no I/O. A dependency-free kernel keeps the build-time link trivial and the audit surface empty. | `date-fns`/`luxon` (rejected: unnecessary for UTC-instant comparison at minute precision; adds supply-chain surface to a security-relevant kernel). |
| TS3 | Date/time handling | Standard language date primitives (ECMAScript `Date` / `number` epoch values), all comparisons on **UTC-normalized instants at minute precision** (BR3.4). DST/offset handling for the organization's timezone is applied only when interpreting `BusinessHoursConfig`, never to stored instants. | FR3.3 (all times UTC), BR3.4 (minute precision, UTC normalization), Q12(c): DST and offset transitions within the organization's timezone must be tested; UTC normalization is already settled in functional design Q9. | A dedicated timezone library (rejected under TS2: UTC instants need no tzdb; business-hours interpretation over `BusinessHoursConfig.timezone` is a pure mapping the kernel owns and tests). |
| TS4 | Versioning & packaging | Semantic versioning per unit; exported as `SchedulingKernelV1` (and future `V2`) per Contract 3. Consumers (U4) pin a major version. Packaged as a build-time library inside the monolith repository. | Contract 3: "Versioned independently — consumers pin `SchedulingKernelV1`, `V2`, etc."; breaking-change process: major version bump, additive changes safe. | Interface versions only in code without semver tags (rejected: Contract 3 explicitly assigns semantic versioning to SchedulingUnit). |
| TS5 | Testing tooling | The test runner/matcher ships with U4's stack choice (same monolith); domain-layer tests are written **test-first (TDD)** per the team's affirmed Testing Posture: failing test → minimal implementation → refactor for the scheduling rules; 80% line coverage floor project-wide applies. Unit tests also assert the NFR1.2.1 latency budget (see below). | Team `## Testing Posture` (affirmed): TDD for domain layer, test-after for adapters. U3 is entirely domain logic, so TDD applies to all of it. | Behavior-driven frameworks (rejected for now: no BDD tooling affirmed; plain TDD matches the affirmed practice). |
| TS6 | Determinism & thread-safety | No shared module-level mutable state; every function reads only its parameters. All exported functions are reentrant and safe for concurrent use. | Q3: "U3 functions must be reentrant and thread-safe" (NFR1.3's concurrency target imposes this on the library even without a runtime of its own); Q7: U3 must be deterministic (same inputs → same outputs). | n/a — this is a constraint, not a selectable alternative. |
| TS7 | Performance envelope (NFR1.2.1) | The pure `checkOverlap` computation SHALL complete in **< 5 ms** for realistic inputs (its budget inside U4's 500 ms booking-creation p95, NFR1.2), achieved by linear O(n) comparison over caller-filtered bookings; the caller must filter `existingBookings` by room and coarse time window before invoking (Q12a). Verified by unit-test timing assertions, not by infrastructure. | Q2: "< 5ms for pure overlap computation"; Q12a: define O(n) behaviour and require the caller to filter by time window before invoking. | A benchmark suite as a deliverable (rejected for v1: a workshop-scope unit test assertion is proportionate; full performance validation is an Operation-phase concern for U4's endpoints). |

## Deferred Choices

- **Exact formatter/linter configuration**: deferred to the project-level tooling decision recorded for the monolith (team `## Code Style`: "Defer to Contract Design for tooling"); the linter runs in CI before merge and failure blocks the PR.
- **Package manager and build orchestrator**: owned by the monolith's Code Generation plan for U4; U3 ships as source within that build, not as an independently published artifact.
- **Property-based/fuzz testing for boundary inputs** (Q12b/f extremes): candidate for the NFR Design stage to size; not a v1 commitment.

## Consequences

- U3 cannot drift from U4's compiler/toolchain version beyond what the monolith's build pins — version alignment is enforced by the shared build, not by a separate release.
- Adding any runtime dependency later is a **reversibility-flagged** decision: it would amend BR3.8 and require re-confirmation of the Contract 3 boundary.
- The zero-dependency stance makes the security-requirements boundary validation (NFR2.7.1) self-contained: input sanitization is implemented in-kernel, not delegated to a validation library.

## Traceability

- Q11 → TS1; BR3.8 + Q6/Q10 → TS2; FR3.3/BR3.4 + Q12(c) → TS3; Contract 3 → TS4; team Testing Posture + Q2 → TS5; Q3 + Q7 → TS6.
- NFR coverage for this unit lives in `security-requirements.md` and `traceability.json`.
