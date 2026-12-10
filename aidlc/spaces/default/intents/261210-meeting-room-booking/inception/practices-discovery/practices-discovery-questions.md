# Practices Discovery Interview — Meeting Room Booking System

> **Instructions**: This file contains structured questions for the five practice areas. Answer by editing the `[Answer]:` tags (replace with your choice letter + text) or discuss with the conductor.
>
> **Source**: Lead draft (`team-practices.md`, `discovered-rules.md`) + blind reviews from Quality, Developer, DevSecOps agents.

---

## 1. Way of Working

**Context**: How the team branches, merges, and integrates work. The org default is trunk-based development with `main` as integration branch, short-lived feature branches (1–3 days), rebased and squash-merged. Hotfixes branch from `main` with expedited review.

**Question**: What branching and integration model should this project use?

```
A. Accept org default — trunk-based, main branch, squash-merge, short-lived feature branches
B. GitHub Flow — feature branches from main, merge via PR (no squash required), main always deployable
C. GitFlow — long-lived develop branch, feature branches from develop, release/hotfix branches
D. Custom — describe your model in Modifications
```

[Answer]: B

**Modifications / notes**:

---

## 2. Walking Skeleton

**Context**: A walking skeleton is a minimal end-to-end slice that runs the whole way through (API → domain → DB), built first to prove the pieces connect before real features go in. The org default is **scope-dependent**: it runs only when the active scope declares `skeleton: on`. For workshop scope with Unit-split Construction, the first Unit would be the skeleton.

**Question**: Should we build a walking skeleton for this project?

```
A. Yes, scope-dependent (org default) — run skeleton when scope declares it; first Unit = full booking flow (availability → book → cancel)
B. Yes, always — run a skeleton for every scope regardless of scope setting
C. No, skip entirely — disable skeleton ceremony for this project
D. Custom — describe your approach
```

[Answer]: A

**Modifications / notes**:

---

## 3. Testing Posture

**Context**: The org default for workshop scope is **test-after methodology** (implement → test) with **no extra coverage floor** beyond "existing suite stays green." The Quality and Developer agents both **object** to this for the booking domain:

- **Quality**: Proposes **hybrid — TDD for domain layer** (overlap prevention P1, idempotency P3, cancellation, time validation P2); test-after for adapters/infrastructure. Also proposes **100% branch coverage + mutation testing ≥80% kill rate** for domain layer as separate blocking gates.
- **Developer**: Proposes **targeted floor for core invariants** — "Core domain invariants (overlap prevention, time validation, idempotency) MUST have unit tests with ≥3 cases each (happy, conflict, edge)" even under workshop scope.
- **DevSecOps**: Accepts test-after for workshop but adds that **security tests (authz, input validation) count toward coverage**.

**Question A**: What testing methodology should the team adopt for the booking domain layer?

```
A. Test-after (org default) — implement domain logic, then write tests
B. TDD for domain layer, test-after for adapters (Quality recommendation) — write failing test first for overlap/idempotency/cancellation/time-validation, then implement
C. BDD for domain layer — Given/When/Then feature files as executable specs for domain rules (P1–P8), test-after for adapters
D. Full TDD — test-first for all layers including adapters
E. Custom — describe your approach
```

[Answer]: B

**Question B**: What coverage floors should apply?

```
A. Org default — no extra floor for workshop scope; existing suite must remain green
B. 80% line coverage project-wide (feature scope floor) + existing suite green
C. Hybrid (Quality) — 80% line project-wide + 100% branch coverage + mutation testing ≥80% kill rate for domain layer (booking/overlap/cancellation)
D. Targeted floor (Developer) — Core domain invariants (P1, P2, P3) MUST have ≥3 test cases each (happy, conflict, edge); no project-wide floor
E. Custom — specify floors per layer
```

[Answer]: B

**Question C**: Should mutation testing be a blocking CI gate for the domain layer?

```
A. Yes (Quality proposal M28) — mutation testing ≥80% kill rate on domain layer blocks merge
B. Advisory only — run mutation testing but don't block merge
C. No — skip mutation testing for workshop scope
D. Decide later — defer to CI Pipeline stage
```

[Answer]: C

**Modifications / notes**:

---

## 4. Deployment

**Context**: Org default — deploy on merge to staging; production deploys require manual approval (tech lead + product owner). Teams with high test coverage/observability may graduate to continuous deployment.

**Question**: What deployment model should this project use?

```
A. Accept org default — staging on merge, production manual approval
B. Continuous deployment to production — every commit auto-deploys to prod (requires high test coverage/observability)
C. Staging on merge, production with additional gates (e.g., scheduled window, additional approvers)
D. Custom — describe your model
```

[Answer]: A

**Modifications / notes**:

---

## 5. Code Style

**Context**: Org default defers to project-level configs (Prettier/ESLint for TS, Black/Ruff for Python, etc.). The Developer agent proposes specific conventions once stack is chosen. The DevSecOps agent **objects** to deferral and mandates: ESLint with `eslint-plugin-security` + `eslint-plugin-no-secrets`, TypeScript strict mode, all as CI gates.

**Question A**: Should we lock in specific formatter/linter/security tooling now?

```
A. Defer (org default) — decide in Contract Design when tech stack is chosen
B. Lock in now (DevSecOps proposal) — ESLint + Prettier + TypeScript strict + eslint-plugin-security + eslint-plugin-no-secrets as CI gates
C. Specify exact configs for this project — describe your preferred setup
```

[Answer]: A

**Question B**: Should we add team-specific code conventions beyond the linter?

```
A. No — linter/formatter is sufficient
B. Yes — add conventions (e.g., "prefer named exports", "all async functions return Result<T, E>", "no raw Date in domain layer")
C. Decide later
```

[Answer]: A

**Modifications / notes**:

---

## 6. Security Rules (DevSecOps Proposals)

**Context**: The DevSecOps agent proposes **17 new mandated rules (M28–M44)** and **6 new forbidden rules (F13–F18)** covering SAST, secret scanning, supply chain, authN/authZ, rate limiting, security headers, and parameterized queries. Key domain-specific additions:

- **S1–S3**: Authenticate all requests; authorize cancellation (owner/admin only); RBAC (employee/admin)
- **S4**: Rate-limit booking endpoints (10 req/min/user)
- **S5**: Log authz decisions
- **S6**: Never expose stack traces
- **S7**: Parameterized queries/ORM only
- **S8**: Security headers (CSP, HSTS, etc.)

**Question**: Should we adopt the DevSecOps proposed security rules?

```
A. Accept all proposed rules (M28–M44, F13–F18) — strong security baseline from v1
B. Accept core authN/authZ rules only (S1–S3, M38–M40) — essential for booking domain; defer SAST/SCA to later
C. Accept authN/authZ + rate limiting + security headers (S1–S4, S6, S8) — practical v1 security
D. Custom — select specific rules to adopt
E. Defer all — decide in later stages (Infrastructure Design, Deployment Pipeline)
```

[Answer]: A

**Modifications / notes**:

---

## 7. Project-Specific Rules (P1–P8)

**Context**: The lead draft proposes 8 project-specific rules for the meeting-room-booking domain. All three support agents **AGREE** with P1–P8 as written.

**Question**: Do you affirm the project-specific rules P1–P8?

```
A. Affirm all P1–P8 as written
B. Affirm with modifications (note below)
C. Reject specific rules (note which and why)
```

[Answer]: A

**Modifications / notes**:

---

## 8. Discovered Rules (M1–M27, F1–F12)

**Context**: 27 mandated rules (M1–M27) and 12 forbidden rules (F1–F12) from org/phase guardrails. Support agents generally AGREE with these as baseline.

**Question**: Do you affirm the discovered rules M1–M27, F1–F12?

```
A. Affirm all as written
B. Affirm with modifications (note below)
C. Reject specific rules (note which and why)
```

[Answer]: A

**Modifications / notes**:

---

## Consolidated Summary Confirmation

**Does this all look correct before I generate the artifact?**

- Looks correct
- Request changes

[Answer]: Looks correct