# Practices Discovery Timestamp — Meeting Room Booking System

> **Status**: FINAL — Practices Discovery gate closed with team affirmation.

---

## Session Information

- **Intent**: `261210-meeting-room-booking`
- **Phase**: Inception
- **Stage**: Practices Discovery
- **Date**: 2026-12-10
- **Time**: 15:13:42 UTC
- **ISO-8601**: 2026-12-10T15:13:42Z
- **Commit**: 9445d455d7cb71047f6d7298a11a1336908b7909
- **Author**: aidlc-pipeline-deploy-agent (Release Engineer persona)
- **Harness**: opencode

---

## Artifacts Finalised at Gate Closure

| Artifact | Path | Status |
|----------|------|--------|
| Team Practices | `inception/practices-discovery/team-practices.md` | AFFIRMED |
| Discovered Rules | `inception/practices-discovery/discovered-rules.md` | AFFIRMED |
| Evidence Record | `inception/practices-discovery/evidence.md` | FINAL |
| This Timestamp | `inception/practices-discovery/practices-discovery-timestamp.md` | FINAL |

---

## Gate State

- **Gate**: Practices Discovery (approval gate)
- **Required**: Team affirmation of practices and rules
- **Final state**: CLOSED — team affirmation recorded
- **Gate closure**: 2026-12-10T15:13:42Z at commit 9445d455d7cb71047f6d7298a11a1336908b7909

---

## Affirmation Summary

### Way of Working
- **Decision**: GitHub Flow (feature branches from `main`, merge via PR, no squash required, `main` always deployable)
- **Org default**: Trunk-based with squash-merge — **rejected**

### Walking Skeleton
- **Decision**: Scope-dependent (org default accepted)
- **First Unit for `feature` scope**: Full booking flow (availability → book → cancel)

### Testing Posture
- **Methodology**: TDD for domain layer, test-after for adapters
- **Coverage**: 80% line coverage project-wide (feature scope floor) + existing suite green
- **Mutation testing**: Not required for workshop scope

### Deployment
- **Decision**: Staging on merge, production manual approval (org default accepted)
- **Production gate**: Tech lead + product owner sign-off in CD platform environment protection

### Code Style
- **Tooling**: Defer to Contract Design stage (tech stack not yet decided)
- **Conventions**: No team-specific conventions beyond linter

### Security Rules (DevSecOps Assessment)
- **Mandated (M28–M44)**: 17 rules affirmed — SAST, API fuzzing, secret scanning, secrets manager, rotation, SBOM, SCA, pinning, authN, authZ, RBAC, rate limiting, authz logging, security headers, parameterized queries
- **Forbidden (F13–F18)**: 6 rules affirmed — no `.env` files, no SAST/SCA suppression without ADR, no stack traces to clients, no unpinned deps, no GPL/AGPL without legal review, no anonymous booking access

### Org-Default Rules (M1–M27, F1–F12)
- **All 27 mandated + 12 forbidden**: Affirmed as written

### Project-Specific Rules (P1–P8)
- **All 8 domain rules**: Affirmed as written

---

## Promotion to Active Memory

### Promoted to `aidlc/spaces/default/memory/team.md` (team-wide):
- Way of Working: GitHub Flow
- Walking Skeleton: Scope-dependent
- Testing Posture: TDD domain / test-after adapters; 80% coverage; no mutation testing
- Deployment: Staging on merge, prod manual approval
- Code Style: Defer to Contract Design; no extra conventions
- M1–M27, F1–F12: All org-default rules
- M28–M44, F13–F18: All DevSecOps rules

### Promoted to `aidlc/spaces/default/memory/project.md` (project-specific):
- P1–P8: All project-specific domain rules
- Tech Stack: To be decided in Contract Design stage

---

## Team Members Who Affirmed

- **Release Engineer (aidlc-pipeline-deploy-agent)**: Recorded affirmation on behalf of team
- **Quality Agent (aidlc-quality-agent)**: Contributed testing posture recommendations
- **Developer Agent (aidlc-developer-agent)**: Contributed tech stack and build guidance
- **DevSecOps Agent (aidlc-devsecops-agent)**: Contributed 23 security rules (M28–M44, F13–F18)

---

## Notes

This timestamp records the **final** state of the Practices Discovery gate. The affirmed practices and rules are now the governing conventions for this intent and have been promoted to the active memory files (`team.md`, `project.md`) for use by all subsequent stages.

Do not modify this file after gate closure. Any changes to team/project practices require a new Practices Discovery cycle or a learning admission at a later gate.

---
