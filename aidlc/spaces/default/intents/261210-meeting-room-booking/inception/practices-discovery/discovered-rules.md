# Discovered Rules — Meeting Room Booking System

> **Status**: AFFIRMED — team affirmation recorded at Practices Discovery gate.
> Rules proposed based on project context (greenfield, meeting-room-booking domain), org defaults, and DevSecOps assessment.
> All rules below affirmed by team. Promoted to `team.md` (team-wide) or `project.md` (project-specific).

---

## Mandated Rules (ALWAYS)

| #  | Rule                                                                                                                                    | Source                                                                | Affirmed? |
|----|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|-----------|
| M1 | All configuration via environment variables or secrets manager — never hardcode credentials, API keys, or secrets                       | Org default (Construction guardrails) / Security best practice        | ✓         |
| M2 | Validate and sanitize all inputs at system boundaries (API, DB, file I/O, external services)                                            | Org default (Construction guardrails)                                 | ✓         |
| M3 | Errors at integration boundaries must be surfaced to caller or logged — no silent failures                                              | Org default (Construction guardrails)                                 | ✓         |
| M4 | Distinguish recoverable errors (retry/fallback) from fatal errors (fail fast)                                                           | Org default (Construction guardrails)                                 | ✓         |
| M5 | Every generated module must be independently executable or clearly document its dependencies                                            | Org default (Construction guardrails)                                 | ✓         |
| M6 | Test files cover happy path + at least two error/edge cases per component                                                               | Org default (Construction guardrails)                                 | ✓         |
| M7 | Tests runnable without manual setup beyond documented prerequisites                                                                     | Org default (Construction guardrails)                                 | ✓         |
| M8 | No tests that always pass regardless of implementation (e.g., `assert True`)                                                            | Org default (Construction guardrails)                                 | ✓         |
| M9 | Requirements must be testable and verifiable — clear pass/fail criterion per requirement                                                | Org default (Inception guardrails)                                    | ✓         |
| M10| Architecture decisions require trade-off analysis — document ≥2 alternatives considered                                                  | Org default (Inception guardrails)                                    | ✓         |
| M11| All ADRs include: Context, Decision, Consequences, Alternatives Rejected                                                               | Org default (Inception guardrails)                                    | ✓         |
| M12| Security & compliance implications addressed for every major architectural decision                                                     | Org default (Inception guardrails)                                    | ✓         |
| M13| User stories follow Given/When/Then (BDD) format for acceptance criteria                                                                | Org default (Inception guardrails)                                    | ✓         |
| M14| Each story identifies actor, action, and business value                                                                                 | Org default (Inception guardrails)                                    | ✓         |
| M15| Stories independently testable — avoid sequence-dependent stories                                                                       | Org default (Inception guardrails)                                    | ✓         |
| M16| No new requirements in inception without documented origin                                                                              | Org default (Inception guardrails)                                    | ✓         |
| M17| Infrastructure changes require security review — document security implications                                                         | Org default (Operation guardrails)                                    | ✓         |
| M18| Never remove/bypass existing security controls without explicit approval + documented rationale                                         | Org default (Operation guardrails)                                    | ✓         |
| M19| IAM, network policy, encryption changes include risk assessment                                                                         | Org default (Operation guardrails)                                    | ✓         |
| M20| All deployment procedures include documented rollback steps                                                                             | Org default (Operation guardrails)                                    | ✓         |
| M21| Production deployments have defined smoke test / health check to verify success                                                         | Org default (Operation guardrails)                                    | ✓         |
| M22| Blue/green or canary strategies document traffic-shifting criteria and abort conditions                                                 | Org default (Operation guardrails)                                    | ✓         |
| M23| SLOs quantified with specific percentages and time windows (e.g., "99.9% over 30-day rolling window")                                   | Org default (Operation guardrails)                                    | ✓         |
| M24| Alerting thresholds set below SLO breach to allow remediation time                                                                      | Org default (Operation guardrails)                                    | ✓         |
| M25| Every new service/component has ≥1 health metric and ≥1 error rate metric                                                               | Org default (Operation guardrails)                                    | ✓         |
| M26| Runbooks include escalation paths and contact information                                                                               | Org default (Operation guardrails)                                    | ✓         |
| M27| Post-incident reviews required for P1/P2 — document timeline, root cause, prevention                                                    | Org default (Operation guardrails)                                    | ✓         |
| M28| ALWAYS run ESLint with `eslint-plugin-security` and `eslint-plugin-no-secrets` in CI; zero warnings allowed                             | DevSecOps assessment (Code Style / SAST)                              | ✓         |
| M29| ALWAYS run TypeScript in strict mode (`strict: true`, `noImplicitAny: true`, `strictNullChecks: true`)                                  | DevSecOps assessment (Code Style)                                     | ✓         |
| M30| ALWAYS run SAST (CodeQL or Semgrep) on every PR; critical/high findings block merge                                                     | DevSecOps assessment (SAST)                                           | ✓         |
| M31| ALWAYS run API contract fuzzing (Schemathesis/newman) against OpenAPI spec in CI                                                        | DevSecOps assessment (DAST / API fuzzing)                             | ✓         |
| M32| ALWAYS run `gitleaks`/`truffleHog` in pre-commit and CI; any secret detection blocks                                                    | DevSecOps assessment (Secret Scanning)                                | ✓         |
| M33| ALWAYS use secrets manager (AWS Secrets Manager / Vault) in production; no plain env vars for secrets                                   | DevSecOps assessment (Secret Management)                              | ✓         |
| M34| ALWAYS rotate secrets on 90-day max cadence; document in runbook                                                                        | DevSecOps assessment (Secret Rotation)                                | ✓         |
| M35| ALWAYS generate SBOM (CycloneDX) on every build; retain 1 year                                                                          | DevSecOps assessment (Supply Chain / SBOM)                            | ✓         |
| M36| ALWAYS run SCA (npm audit / Dependabot / Snyk) on every PR; critical/high CVEs block merge                                              | DevSecOps assessment (Supply Chain / SCA)                             | ✓         |
| M37| ALWAYS pin dependencies via lockfile; `package-lock.json` committed                                                                     | DevSecOps assessment (Supply Chain / Pinning)                         | ✓         |
| M38| ALWAYS authenticate every API request (JWT/session with HttpOnly, Secure, SameSite=Strict)                                              | DevSecOps assessment (Booking-System AuthN)                           | ✓         |
| M39| ALWAYS authorize cancellation — only booking owner or admin                                                                             | DevSecOps assessment (Booking-System AuthZ)                           | ✓         |
| M40| ALWAYS enforce RBAC: `employee` (own bookings), `admin` (all rooms/bookings)                                                            | DevSecOps assessment (Booking-System RBAC)                            | ✓         |
| M41| ALWAYS rate-limit booking endpoints (e.g., 10 req/min per user)                                                                         | DevSecOps assessment (Booking-System Rate Limiting)                   | ✓         |
| M42| ALWAYS log authz decisions (allow/deny) with user, resource, action, timestamp                                                          | DevSecOps assessment (Booking-System Audit)                           | ✓         |
| M43| ALWAYS set security headers: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy                                        | DevSecOps assessment (Security Headers)                               | ✓         |
| M44| ALWAYS use parameterized queries / ORM — never string-concatenate SQL                                                                   | DevSecOps assessment (SQL Injection Prevention)                       | ✓         |

---

## Forbidden Rules (NEVER)

| #  | Rule                                                                                                                                    | Source                                                                | Affirmed? |
|----|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|-----------|
| F1 | NEVER hardcode credentials, API keys, or secrets in code or config files                                                                | Org default (Construction guardrails)                                 | ✓         |
| F2 | NEVER leave unresolved import errors, missing type definitions, or broken references                                                    | Org default (Construction guardrails)                                 | ✓         |
| F3 | NEVER generate partial implementations or placeholder stubs without explicit TODO + rationale                                           | Org default (Construction guardrails)                                 | ✓         |
| F4 | NEVER silence failures — errors must be surfaced or logged                                                                              | Org default (Construction guardrails)                                 | ✓         |
| F5 | NEVER carry forward unresolved contradictions between requirements                                                                      | Org default (Inception guardrails)                                    | ✓         |
| F6 | NEVER use ambiguous language ("fast", "easy", "user-friendly") without measurable threshold                                             | Org default (Inception guardrails)                                    | ✓         |
| F7 | NEVER introduce implementation details (architecture, tech stack, code) in ideation artifacts                                           | Org default (Ideation guardrails)                                     | ✓         |
| F8 | NEVER carry forward scope decisions not explicitly approved                                                                             | Org default (Ideation guardrails)                                     | ✓         |
| F9 | NEVER present speculation as fact — label uncertain claims as "hypothesis" or "assumption"                                              | Org default (Ideation guardrails)                                     | ✓         |
| F10| NEVER remove or bypass existing security controls without explicit approval                                                             | Org default (Operation guardrails)                                    | ✓         |
| F11| NEVER deploy to production without smoke test / health check verification                                                               | Org default (Operation guardrails)                                    | ✓         |
| F12| NEVER set alerting thresholds at or above SLO breach                                                                                    | Org default (Operation guardrails)                                    | ✓         |
| F13| NEVER commit `.env` files or any `*.env*` pattern (enforce in `.gitignore`)                                                             | DevSecops assessment (Secret Scanning)                                | ✓         |
| F14| NEVER suppress SAST/SCA findings without documented risk acceptance (ADR-linked)                                                        | DevSecOps assessment (SAST/SCA Governance)                            | ✓         |
| F15| NEVER expose stack traces or internal errors to clients — generic error codes only                                                      | DevSecOps assessment (Booking-System Error Handling)                  | ✓         |
| F16| NEVER use unpinned dependencies (`*`, `latest`, `^` without lockfile)                                                                   | DevSecOps assessment (Supply Chain / Pinning)                         | ✓         |
| F17| NEVER introduce GPL/AGPL dependencies without legal review                                                                              | DevSecOps assessment (License Compliance)                             | ✓         |
| F18| NEVER allow anonymous access to booking/cancellation endpoints                                                                          | DevSecOps assessment (Booking-System AuthN/AuthZ)                     | ✓         |

---

## Project-Specific Rules (Meeting Room Booking Domain)

> These arise from the project description: employees check available rooms, book with room/date/time/user, prevent overlapping bookings, allow cancellation. No external calendar integration for v1.

| #  | Rule                                                                                                                                    | Type       | Rationale                                                                         | Affirmed? |
|----|-----------------------------------------------------------------------------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------|-----------|
| P1 | ALWAYS enforce booking overlap prevention at the database level (unique constraint or transactional check)                              | MANDATED   | Core domain invariant — overlapping bookings break the primary use case           | ✓         |
| P2 | ALWAYS validate booking time ranges (start < end, within business hours if applicable) at API boundary                                  | MANDATED   | Input validation at system boundary per M2                                        | ✓         |
| P3 | ALWAYS support idempotent booking creation (client-generated idempotency key)                                                           | MANDATED   | Prevents duplicate bookings on retry                                              | ✓         |
| P4 | ALWAYS audit log booking create/cancel/modify with user, timestamp, room, time range                                                    | MANDATED   | Compliance / traceability for shared resource                                     | ✓         |
| P5 | NEVER allow booking modification that creates an overlap — treat as cancel + rebook with validation                                     | FORBIDDEN  | Maintains overlap prevention invariant                                            | ✓         |
| P6 | NEVER expose internal room IDs directly — use opaque references or slugs in APIs                                                        | FORBIDDEN  | Prevents enumeration / information leakage                                        | ✓         |
| P7 | ALWAYS paginate room availability queries — never return unbounded lists                                                                | MANDATED   | Performance / DoS protection                                                      | ✓         |
| P8 | NEVER delete rooms with active or future bookings — soft-delete or block with migration                                                 | FORBIDDEN  | Data integrity / referential integrity                                            | ✓         |

---

## Instructions for the Team

1. Review each rule above.
2. Check **Affirmed?** for rules you accept as-is.
3. For rules you want to modify: note the change in a comment or separate document.
4. For rules you reject: leave unchecked and note why.
5. Add any additional rules specific to your team/context.
6. At the Practices Discovery gate, affirmed rules are promoted to `team.md` (team-wide) or `project.md` (project-specific).

---
