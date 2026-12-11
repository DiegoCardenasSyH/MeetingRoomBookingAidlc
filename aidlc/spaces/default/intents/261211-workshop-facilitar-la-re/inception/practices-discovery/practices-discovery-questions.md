# Practices Discovery — Interview Questions

> Answer these five questions to affirm how your team works. Your answers will be written to `aidlc/spaces/default/memory/team.md` and `aidlc/spaces/default/memory/project.md`.

---

## 1. How should the team work with Git?

**Glossary**: A **branching strategy** is how the team creates, merges, and releases code via Git branches.

**Current team practice (from team.md)**: GitHub Flow — feature branches from `main`, merge via pull request without mandatory squash, `main` always deployable.

**Options:**

A. **GitHub Flow** (current team practice) — feature branches from `main`, merge via PR, no squash required, `main` always deployable
B. **Trunk-based development** (org default) — short-lived feature branches (1–3 days), rebased onto `main`, squash-merged; hotfixes branch from `main`
C. **GitFlow** — long-lived `develop` branch, feature branches from `develop`, release branches, hotfix branches from `main`
D. **Other** — describe your preferred branching strategy

[Answer]: D. long-lived `develop` branch, feature branches from `develop`.

---

## 2. Build a thin end-to-end slice first?

**Glossary**: A **walking skeleton** is a minimal version that runs the whole way through, built first to prove the pieces connect before the real features go in.

**Current team practice (from team.md)**: Scope-dependent (org default). Runs only when the active scope declares `skeleton: on`. For the `feature` scope, the first Unit exercises the full booking flow: room availability → create booking → cancel booking.

**Options:**

A. **Scope-dependent** (current team practice / org default) — runs only when the scope declares `skeleton: on`; for `workshop` scope, typically off unless explicitly enabled
B. **Always run a walking skeleton** — build the thin end-to-end slice first for every new piece of work
C. **Never run a walking skeleton** — skip the skeleton ceremony entirely
D. **Other** — describe your preference

[Answer]: A

---

## 3. How should tests be written and organized?

**Glossary**: **TDD (Test-Driven Development)** means write a failing test first, then implement code to pass it. **Test-after** means implement the code first, then write tests.

**Current team practice (from team.md)**: TDD for domain layer (booking logic, overlap prevention, cancellation rules); test-after for adapters (database, HTTP, external services). 80% line coverage floor project-wide. No mutation testing for workshop scope.

**Options:**

A. **TDD for domain, test-after for adapters** (current team practice) — test-first for domain logic, test-after for infrastructure; 80% line coverage floor project-wide
B. **Test-after for everything** (org default for workshop scope) — implement each layer, then write tests; no extra coverage floor for workshop scope
C. **BDD (specification-driven)** — write Given/When/Then scenarios before implementation; tests serve as living documentation
D. **Custom** — describe your mix (e.g., BDD scenarios before, unit tests after)

[Answer]: A

---

## 4. How should deployments work?

**Current team practice (from team.md)**: Staging deployments trigger automatically on merge to `main`. Production deployments require manual approval (tech lead + product owner sign-off) in the CD platform's environment protection.

**Options:**

A. **Staging on merge, production manual approval** (current team practice / org default) — auto-deploy to staging on merge to `main`; production requires manual approval
B. **Continuous deployment to production** — every commit that passes all gates auto-deploys to production
C. **Additional environments / gates** — describe extra environments or approval gates you need
D. **Other** — describe your deployment model

[Answer]: A

---

## 5. How should code style be enforced?

**Current team practice (from team.md)**: Defer exact formatter/linter choice to Contract Design stage (tech stack not yet decided). No team-specific conventions beyond what the linter enforces.

**Options:**

A. **Defer to Contract Design** (current team practice) — decide formatter/linter when tech stack is chosen in Contract Design; no extra conventions beyond linter
B. **Pre-configure now** — choose and configure Prettier/ESLint (TypeScript), Black/Ruff (Python), or language defaults now
C. **Add team conventions** — specify conventions beyond linter (e.g., "prefer named exports", "async functions return Result<T,E>")
D. **Other** — describe your code style approach

[Answer]: A

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct