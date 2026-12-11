# Evidence — Practices Discovery

> What was inspected and inferred to produce the lead draft. For greenfield: based on org.md defaults and project description.

## Sources Inspected

1. **aidlc/spaces/default/memory/org.md** — Framework defaults (org-level rules)
   - Way of Working: trunk-based development, integration branch = `main`, squash-merge for Construction worktrees
   - Walking Skeleton: scope-dependent, runs when `skeleton: on`
   - Testing Posture: test-after methodology, implement → test ordering, workshop scope adds no extra test floor
   - Deployment: staging on merge, production manual approval
   - Code Style: defer to project configs, linter in CI blocks PR

2. **aidlc/spaces/default/memory/team.md** — Team's previously affirmed practices
   - Way of Working: GitHub Flow (feature branches from `main`, merge via PR, no squash required, `main` always deployable)
   - Walking Skeleton: scope-dependent (org default affirmed); for `feature` scope, first Unit exercises full booking flow
   - Testing Posture: TDD for domain layer, test-after for adapters; 80% line coverage project-wide; no mutation testing for workshop scope
   - Deployment: staging on merge, production manual approval (org default affirmed)
   - Code Style: defer to Contract Design for tooling; no extra conventions beyond linter

3. **aidlc/spaces/default/memory/project.md** — Project-level rules (empty, no specializations yet)

4. **Project description** (from intent capture):
   - Greenfield workshop project: meeting-room-booking system
   - Core domain: room availability, booking creation, overlap prevention, cancellation
   - No external calendar integration for v1
   - Success criteria: find free room → book → cancel; system rejects overlapping bookings
   - Scope: `workshop`

5. **Practices Discovery Interview** (this intent):
   - Way of Working: **D (Other)** — long-lived `develop` branch, feature branches from `develop` (GitFlow-like)
   - Walking Skeleton: **A** — Scope-dependent (org default)
   - Testing Posture: **A** — TDD for domain, test-after for adapters; 80% line coverage project-wide
   - Deployment: **A** — Staging on merge, production manual approval
   - Code Style: **A** — Defer to Contract Design

## Inferences

- **Way of Working**: Team's previously affirmed practice was GitHub Flow with `main` as integration branch. Org default is trunk-based with squash-merge to `main`. **Interview selection D** chooses a GitFlow-like model: long-lived `develop` branch as integration branch, feature branches from `develop`, `main` reserved for releases/hotfixes. This is a project-specific override of both org default and team.md. Proposed: GitFlow-like with `develop` as integration branch.

- **Walking Skeleton**: Team affirmed scope-dependent (org default). The `workshop` scope typically has `skeleton: off` for rapid iteration. **Interview selection A** confirms scope-dependent (org default). Proposed: scope-dependent, off for workshop unless explicitly enabled.

- **Testing Posture**: Org default for workshop scope is test-after with no extra floor. Team has affirmed hybrid TDD (domain) + test-after (adapters) with 80% coverage project-wide. **Interview selection A** confirms the hybrid approach with 80% floor. Proposed: hybrid approach with 80% floor, as team affirmed.

- **Deployment**: Both org default and team affirmation match: staging on merge, production manual approval. **Interview selection A** confirms. Proposed: same, with staging deploying on merge to `develop` (the integration branch).

- **Code Style**: Both org default and team affirmation defer to project configs / Contract Design. No team conventions. **Interview selection A** confirms. Proposed: defer to Contract Design.

- **Hard constraints (discovered-rules.md)**: Interview selections imply mandated/forbidden rules around branching model and deployment gates. Proposed: ALWAYS use `develop` as integration branch; ALWAYS merge to `main` only for releases/hotfixes; NEVER merge features directly to `main`; NEVER bypass staging deployment gate.
