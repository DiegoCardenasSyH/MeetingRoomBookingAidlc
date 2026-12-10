# Team-Level Rules

> This team's affirmed practices and corrections. Loaded after `org.md` as
> strict-additive guidance.
> Populated by the practices-discovery affirmation gate. Edit at the gate,
> not directly.

## Way of Working

**Org default (suggested)**: Trunk-based development. Integration branch = `main`. Feature branches are short-lived (1–3 days), rebased onto `main`, and squash-merged. Hotfixes branch from `main` and merge back via expedited review.

**Team decision** — **GitHub Flow (affirmed)**:

- [x] GitHub Flow: feature branches from `main`, merge via PR, no squash required, `main` always deployable
- [ ] Accept org default as written (trunk-based with squash-merge)
- [ ] Use a different model (e.g., GitFlow, GitHub Flow with long-lived `develop`)

**Modifications / notes**: Team uses GitHub Flow — feature branches from `main`, merged via pull request without mandatory squash. `main` is always deployable. Hotfixes branch from `main` and merge back via expedited review.

---

## Walking Skeleton

**Org default (suggested)**: Scope-dependent. Runs only when the active scope declares `skeleton: on`. In checkpoint-enabled solo work with a non-empty Unit DAG, the first Unit is the smallest working integrated slice. It runs through all applicable per-unit stages including Code Generation before later Units. Verified with the intent's recorded, human-authorized Construction Verification Command, then requires the human's skeleton checkpoint approval.

**Team decision** — **Scope-dependent (org default affirmed)**:

- [x] Accept org default as written (scope-dependent; runs when `skeleton: on`)
- [ ] Accept with modifications (describe below)
- [ ] Skip walking skeleton entirely for this project (`skeleton: off`)
- [ ] Run walking skeleton for every scope

**Modifications / notes**: For the `feature` scope (likely for this work), the first Unit exercises the full booking flow: room availability → create booking → cancel booking. This is the smallest working integrated slice for the meeting-room-booking domain.

---

## Testing Posture

**Org default (suggested)**:
- **Methodology**: test-after
- **Methodology evidence**: implement each applicable testable layer, then write and run that layer's tests
- **Ordering**: implement → test
- **Scope floors** (additive to the selected Test Strategy):
  - `mvp`, `enterprise`, `feature`, `infra`: 80% line-coverage floor + CI execution before merge
  - `bugfix`, `security-patch`: targeted regression for the specific bug/vulnerability; existing suite must remain green
  - `express`: Minimal strategy — requirement-driven unit tests (one per requirement, happy-path floor per component); existing tests green
  - `poc`, `refactor`, `workshop`, `classic`: no extra new-test floor; existing suite must remain green

**Team decision** — **TDD for domain layer, test-after for adapters; 80% line coverage project-wide; no mutation testing (affirmed)**:

- [ ] Accept org default as written (test-after, 80% for feature scope)
- [x] Adopt **TDD (test-first) for domain layer**, test-after for adapters/infrastructure
- [ ] Adopt BDD (specification-driven) as methodology
- [x] **80% line coverage floor project-wide** (feature scope floor applies) + existing suite must remain green
- [x] **No mutation testing** for workshop scope
- [ ] Other (describe below)

**Modifications / notes**: 
- **Methodology**: TDD for domain layer (booking logic, overlap prevention, cancellation rules); test-after for adapters (database, HTTP, external services).
- **Coverage**: 80% line coverage minimum project-wide (additive to selected Test Strategy). Existing test suite must remain green on every merge.
- **Mutation testing**: Not required for workshop scope.

---

## Guard Policy

<!-- Affirmed by the team. Mode: strict, relaxed, or off. Strict here holds for every intent, whatever one person asks in chat; relaxed or off here applies to every intent whose policy came from its scope, unless project.md or the person sets another; changing this line changes it. A section under the retired Change Control heading, written by an earlier release, is still read. -->

## Deployment

**Org default (suggested)**: Deploy on merge to staging environments. Production deploys gate on a separate manual approval — typically tech lead + product owner sign-off in the CD platform's environment protection. Teams with high test coverage and observability may graduate to continuous deployment to production; that is a team decision, not a framework default.

**Team decision** — **Staging on merge, production manual approval (org default affirmed)**:

- [x] Accept org default as written (staging on merge, production manual approval)
- [ ] Continuous deployment to production (every commit auto-deploys)
- [ ] Additional environments / gates (describe below)

**Modifications / notes**: Staging deployments trigger automatically on merge to `main`. Production deployments require manual approval (tech lead + product owner sign-off) in the CD platform's environment protection. Team may graduate to continuous deployment to production once test coverage and observability are proven.

---

## Code Style

**Org default (suggested)**: Defer to project-level configurations.
- **Formatter**: Prettier (JS/TS), Black (Python), `gofmt` (Go), or language-default. Configured in repo root (`.prettierrc`, `pyproject.toml`, etc.).
- **Linter**: ESLint, Ruff, golangci-lint, etc. Run in CI before merge; failure blocks the PR.
- **Naming conventions**: Language idiomatic (camelCase for JS/TS, snake_case for Python, etc.). No project-wide rename rules unless team affirms one.
- Framework code-style suggestions only fire if the linter doesn't already cover them.

**Team decision** — **Defer to Contract Design for tooling; no extra conventions (affirmed)**:

- [x] Accept org default as written (defer to project configs)
- [x] **Defer exact formatter/linter choice to Contract Design stage** (tech stack not yet decided)
- [x] **No team-specific conventions beyond the linter** (e.g., no "prefer named exports", no "async functions return Result<T,E>")

**Modifications / notes**: Tech stack will be decided in Contract Design / Architecture stages. At that point, the project will configure Prettier/ESLint (TypeScript), Black/Ruff (Python), or language defaults. No additional team conventions beyond what the linter enforces.

---
## Forbidden

<!-- Team-specific forbidden patterns -->

## Mandated

<!-- Team-specific mandates -->

## Corrections

<!-- Self-learning loop appends here. -->
