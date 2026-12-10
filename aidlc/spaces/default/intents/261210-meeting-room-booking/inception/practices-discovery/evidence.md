# Practices Discovery Evidence — Meeting Room Booking System

> **Status**: AFFIRMED — records what was inspected/inferred and the team's decisions at the Practices Discovery gate.
> Greenfield project: no existing codebase, no prior team conventions to discover.

---

## Project Context (from project description)

**Domain**: Meeting room booking system for employees
- Check available rooms
- Book room with: room, date, time, user
- Prevent overlapping bookings
- Allow cancellation
- No external calendar integration for v1

**Project type**: Greenfield (no existing code)

**Scope for v1**: Core booking flow only — availability, create booking, cancel booking, overlap prevention

---

## Sources Inspected

| Source | Type | Findings |
|--------|------|----------|
| `aidlc/spaces/default/memory/org.md` | Org-level rules (framework defaults) | Provided all baseline defaults for Way of Working, Walking Skeleton, Testing Posture, Deployment, Code Style, plus guardrails for Inception/Construction/Operation/Ideation phases |
| `aidlc/spaces/default/memory/team.md` | Team-level rules | Empty — no affirmed team practices yet (greenfield) |
| `aidlc/spaces/default/memory/project.md` | Project-level rules | Empty — no project specialisations yet (greenfield) |
| `aidlc/spaces/default/memory/phases/*.md` | Phase guardrails | Inception, Construction, Operation, Ideation guardrails — source of mandated/forbidden rules in discovered-rules.md |
| Project description (user input) | Requirements brief | Meeting room booking domain specifics → project-specific rules (P1–P8) |
| `aidlc/active-memory/*.md` | Active memory copies | Mirror of org/team/project/phase files at session start |
| `aidlc/spaces/default/intents/261210-meeting-room-booking/inception/practices-discovery/contributions/aidlc-quality-agent.md` | Quality Agent contribution | Test strategy recommendations, coverage floors, mutation testing guidance |
| `aidlc/spaces/default/intents/261210-meeting-room-booking/inception/practices-discovery/contributions/aidlc-developer-agent.md` | Developer Agent contribution | Tech stack guidance, build tooling, dependency management |
| `aidlc/spaces/default/intents/261210-meeting-room-booking/inception/practices-discovery/contributions/aidlc-devsecops-agent.md` | DevSecOps Agent contribution | **17 mandated rules (M28–M44) and 6 forbidden rules (F13–F18)** covering SAST, DAST, secret scanning, supply chain, authN/authZ, security headers, rate limiting, SQL injection prevention |

---

## Team Decisions (Interview Answers — Practices Discovery Gate)

### 1. Way of Working — **GitHub Flow (Option B)**
- **Decision**: Feature branches from `main`, merge via PR, no squash required, `main` always deployable
- **Rejected**: Org default trunk-based with squash-merge
- **Rationale**: Team prefers GitHub Flow for its simplicity and explicit PR-based review; `main` stays deployable without mandatory squash

### 2. Walking Skeleton — **Scope-dependent (Option A, org default accepted)**
- **Decision**: Accept org default — runs only when active scope declares `skeleton: on`
- **First Unit for `feature` scope**: Full booking flow (availability → book → cancel)
- **Rationale**: Greenfield project benefits from early integration verification; scope-dependent avoids ceremony for poc/refactor scopes

### 3. Testing Posture
- **QA (Methodology) — Option B**: TDD for domain layer, test-after for adapters
- **QB (Coverage) — Option B**: 80% line coverage project-wide (feature scope floor) + existing suite green
- **QC (Mutation Testing) — Option C**: No mutation testing for workshop scope
- **Rationale**: Domain layer (booking logic, overlap prevention) benefits from test-first; adapters (DB, HTTP) pragmatic test-after; 80% floor aligns with feature scope; mutation testing deferred

### 4. Deployment — **Org default (Option A)**
- **Decision**: Staging on merge, production manual approval (tech lead + product owner sign-off)
- **Rejected**: Continuous deployment to production
- **Rationale**: Appropriate for v1 where observability and test coverage are still being built; team can graduate to CD later

### 5. Code Style
- **QA (Tooling) — Option A**: Defer to Contract Design for exact formatter/linter choice
- **QB (Conventions) — Option A**: No team-specific conventions beyond linter
- **Rationale**: Tech stack not yet decided; Contract Design / Architecture stages will choose stack and configure tooling

### 6. Security Rules — **Accept ALL DevSecOps proposed rules (Option A)**
- **Decision**: Affirm all 17 mandated rules (M28–M44) and 6 forbidden rules (F13–F18) from DevSecOps assessment
- **Coverage**: SAST (CodeQL/Semgrep), API fuzzing, secret scanning (gitleaks pre-commit + CI), secrets manager (AWS Secrets Manager/Vault), secret rotation (90-day), SBOM (CycloneDX), SCA (npm audit/Dependabot), dependency pinning, authN (JWT/session), authZ (RBAC employee/admin), rate limiting (10 req/min), authz decision logging, security headers (CSP, HSTS, etc.), parameterized queries
- **Forbidden**: `.env` files, SAST/SCA suppression without ADR, stack traces to clients, unpinned dependencies, GPL/AGPL without legal review, anonymous booking access

### 7. Project-Specific Rules (P1–P8) — **Affirm all as written (Option A)**
- All 8 domain-specific rules affirmed without modification

### 8. Discovered Rules (M1–M27, F1–F12) — **Affirm all as written (Option A)**
- All 27 org-default mandated rules and 12 forbidden rules affirmed without modification

---

## Resolved Gaps (from evidence.md draft)

| Gap # | Gap | Resolution |
|-------|-----|------------|
| 1 | Team size & structure | GitHub Flow works for small-to-medium teams; PR review handles review requirements |
| 2 | Target tech stack | **Deferred to Contract Design stage** — will choose TypeScript/Node.js, Python, or Go; formatter/linter follows stack |
| 3 | Test strategy selection | **`feature` scope** — 80% line coverage floor applies; TDD for domain, test-after for adapters |
| 4 | Observability stack | **Deferred** — SLOs (M23), metrics (M25), alerting (M24) will use chosen stack (Prometheus/Grafana, CloudWatch, Datadog) |
| 5 | CD platform | **Deferred** — GitHub Actions, GitLab CI, or CodePipeline; deployment gates (staging on merge, prod manual) platform-agnostic |
| 6 | Secrets management | **Resolved** — M33 mandates AWS Secrets Manager or HashiCorp Vault in production; no plain env vars for secrets |
| 7 | Incident severity definitions | **Deferred** — P1/P2 criteria for M27 to be defined in Operation phase (incident-response stage) |
| 8 | Business hours / timezone handling | **Deferred** — P2 validation rules (within business hours) to be specified in functional-design stage |

---

## Artifacts Produced This Session (Final)

- `team-practices.md` — five-section affirmed practices (Way of Working, Walking Skeleton, Testing Posture, Deployment, Code Style)
- `discovered-rules.md` — 44 mandated rules (M1–M44), 18 forbidden rules (F1–F18), 8 project-specific rules (P1–P8), all with ✓ affirmation
- `practices-discovery-timestamp.md` — final timestamp with gate closure details
- This file (`evidence.md`) — inspection/inference record with team decisions and resolved gaps

---

## Promotion to Active Memory

At Practices Discovery gate closure, the following rules are promoted:

### To `aidlc/spaces/default/memory/team.md` (team-wide):
- **Way of Working**: GitHub Flow (feature branches from main, merge via PR, no squash required, main always deployable)
- **Walking Skeleton**: Scope-dependent (org default accepted)
- **Testing Posture**: TDD for domain layer, test-after for adapters; 80% line coverage project-wide; no mutation testing for workshop scope
- **Deployment**: Staging on merge, production manual approval
- **Code Style**: Defer to Contract Design for tooling; no extra conventions beyond linter
- **M1–M27, F1–F12**: All org-default rules affirmed
- **M28–M44, F13–F18**: All DevSecOps proposed rules affirmed

### To `aidlc/spaces/default/memory/project.md` (project-specific):
- **P1–P8**: All project-specific domain rules affirmed
- **Tech Stack**: To be decided in Contract Design (recorded there)

---

## Next Steps

1. ✅ Practices Discovery gate **CLOSED** — team affirmation recorded
2. Workflow proceeds to Inception stages: `requirements-analysis` → `domain-design` → `contract-design` → `user-stories` → `units-generation` → `delivery-planning` → `practices-discovery` (complete)
3. Tech stack decision in `contract-design` stage will finalize formatter/linter configuration
4. Observability stack, CD platform, incident severity, and business hours to be resolved in subsequent stages

---
