# Infrastructure Design Questions — u3-scheduling (SchedulingUnit)

> **Unit**: u3-scheduling (SchedulingUnit, `library` kind)
> **Source**: Infrastructure Design stage. Because the unit kind is `library`, `infrastructure-specification.md` and `monitoring-design.md` do not apply to this Unit (no deployed services, no runtime metrics); the design artifacts are `cicd-pipeline.md` and `traceability.json`. Questions below cover the genuine CI/CD gaps for a pure library that ships as source inside the monolith build (tech-stack TS4, Contract 3).

## Q1. [pipeline] CI ownership for U3 within the Teams Across Repos flow

The source repository (meeting-room-booking-app) is a separate repo from this AI-DLC workspace, and U3 ships as source linked into U4's build (TS4: "U3 ships as source within that build, not as an independently published artifact"). Who owns U3's continuous-integration job?

- A. One monolith pipeline owns everything: a single CI workflow runs lint/type-check/tests for the whole repo (U3 sources included) on every PR and on merge to `main`; U3 gets no pipeline config of its own
- B. U3 keeps its own CI workflow (scoped to the `scheduling/` path) inside the same repo, so kernel tests run even when only U3 files change; the monolith pipeline depends on it via required checks
- C. U3's tests run only as part of U4's pre-merge checks; no standalone kernel job
- X. Other (please specify)

[Answer]: B. U3 keeps its own CI workflow (scoped to the `scheduling/` path) inside the same repo, so kernel tests run even when only U3 files change; the monolith pipeline depends on it via required checks

## Q2. [pipeline] Stage gates for U3 on a pull request

Per GitHub Flow (feature branch → PR → merge to `main`) and the affirmed testing posture (TDD, 80% line coverage floor, timing assertion for the < 5 ms budget at n = 1,000), which checks must pass before U3's PR can merge?

- A. Lint + type-check + full U3 unit-test suite with the 80% coverage floor + the < 5 ms timing assertion — all required on the PR; no security scan (no I/O, no secrets, nothing to scan beyond lint)
- B. Same as A, plus a dependency-vulnerability audit step (even though U3 has zero runtime dependencies, the lockfile/build still merits an `npm audit`-style gate)
- C. Lighter: lint + tests only; coverage floor and timing assertion enforced on merge to `main` rather than per-PR
- X. Other (please specify)

[Answer]: A. Lint + type-check + full U3 unit-test suite with the 80% coverage floor + the < 5 ms timing assertion — all required on the PR; no security scan (no I/O, no secrets, nothing to scan beyond lint)

## Q3. [pipeline] Version stamping on merge to `main`

TS4 assigns semantic versioning to SchedulingUnit, and Contract 3 has consumers pin `SchedulingKernelV1`. With staging deploying automatically on merge to `main`, what should happen to U3's version on merge?

- A. CI stamps the merge (a `v1.x.y` git tag derived from conventional commits) without publishing anything — the tag is the audit marker; U4 keeps consuming source
- B. No version stamping in CI for v1: the version lives only in code (`SchedulingKernelV1` naming); tagging is deferred until U3 is ever extracted to its own package
- C. Stamp and generate changelog notes per merge, kept in the repo
- X. Other (please specify)

[Answer]: A. CI stamps the merge (a `v1.x.y` git tag derived from conventional commits) without publishing anything — the tag is the audit marker; U4 keeps consuming source

## Q4. [pipeline] Rollback story for a library unit

Deployment rollback is trivial for services (redeploy previous artifact), but a library's "rollback" is different. What is U3's documented rollback procedure in the pipeline design?

- A. Git revert of the offending merge on `main`, re-run of the same CI gates; U4 consumes source at the fixed commit, so a revert is the whole story (no artifact to roll back)
- B. Version-pin strategy: U4's build pins the last tagged `v1.x.y`, so rollback = re-point the pin; the revert lands through the normal PR flow afterwards
- C. No rollback procedure documented for U3 in v1; the monolith's own rollback covers it
- X. Other (please specify)

[Answer]: A. Git revert of the offending merge on `main`, re-run of the same CI gates; U4 consumes source at the fixed commit, so a revert is the whole story (no artifact to roll back)

## Q5. [pipeline] Secrets and environment needs for U3's pipeline stages

U3 has no deploy target of its own (no infrastructure, no secrets at runtime — security-design SD6). Confirm the pipeline design records no secrets management or environment provisioning for U3 beyond the shared repo/runner setup.

- A. Confirmed — no secrets, no environments, no deploy targets for U3's stages; the pipeline needs only the repo's standard checkout + toolchain
- B. Confirmed for secrets, but record the CI runner/toolchain prerequisites (Node/TypeScript version, package manager cache) as U3's only environment dependency
- C. Other arrangement (please specify)
- X. Other (please specify)

[Answer]: B. Confirmed for secrets, but record the CI runner/toolchain prerequisites (Node/TypeScript version, package manager cache) as U3's only environment dependency

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
