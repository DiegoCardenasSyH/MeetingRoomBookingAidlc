# Infrastructure Design Questions — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`) — immutable audit trail, admin-only query
> **Source**: nfr-design/* (performance/security/scalability/reliability/observability designs), logical-components.md, components.md (AuditComponent), functional-spec.md, contract-summary.md (Contracts 4/6/7)
> **Mode**: I'll edit the file

---

## Q1. [Deployment] Where should the monolith (which carries this audit module) be hosted?

Context: the audit unit is a module of the single monolith deployable (TypeScript/Node + PostgreSQL, monolith-shared per the tech-stack decision). It therefore inherits whatever hosting platform the monolith gets; the pilot is small (5–10 rooms, 50 concurrent users) and staging deploys on every merge to `main`.

- A. Containers on AWS: the monolith as a container image behind a load balancer (e.g. ECS Fargate), one small service in each environment
- B. Serverless: the monolith behind Lambda + API Gateway (Node.js runtime)
- C. Self-managed: a VM / non-AWS host the team controls directly
- X. Other (please specify)

[Answer]: Docker containers on a single VM/host (docker-compose) — workshop-minimal; health probes and multi-replica handled manually

---

## Q2. [Database] How should the shared PostgreSQL be provisioned?

Context: all units share one PostgreSQL database; audit rows commit in booking transactions and live indefinitely (BR1.8). Reliability design relies on the database's standard backup / point-in-time recovery, and the audit-scoped DB role implements the INSERT/SELECT-only privilege.

- A. Managed service: a managed PostgreSQL (e.g. RDS PostgreSQL), single small instance in staging, storage encryption on, automated backups with point-in-time recovery
- B. Self-hosted PostgreSQL on the compute host (simplest, backups are the team's job)
- X. Other (please specify)

[Answer]: B. Self-hosted PostgreSQL on the compute host (simplest, backups are the team's job)

---

## Q3. [Monitoring] Which backend should collect the structured audit log lines (Q5=B of NFR Design left the backend to this stage)?

Context: the audit unit emits structured JSON log lines only (audit_write, audit_query signals); alerts derive from log-based metrics. Whichever backend is chosen becomes the monolith-wide observability platform.

- A. AWS CloudWatch Logs with metric filters: log lines ship to CloudWatch; NFR4.1/4.2/4.3 become metric filters with alarms routed by severity
- B. Self-hosted stack: structured logs to stdout, collected (e.g. Loki/Prometheus + Grafana or equivalent) on the same infrastructure
- X. Other (please specify)

[Answer]: B. Self-hosted stack: structured logs to stdout, collected (e.g. Loki/Prometheus + Grafana or equivalent) on the same infrastructure

---

## Q4. [CI/CD] Which pipeline should build, test, and deploy the monolith?

Context: staging deploys on every merge to `main` (team practice), production requires manual approval; linter runs in CI before merge and failure blocks the PR (Code Style practice). The audit unit ships inside the monolith's pipeline — it has no pipeline of its own.

- A. GitHub Actions: lint → test → build → deploy staging on merge to `main` → manual approval gate → deploy production
- B. AWS CodePipeline: same stages with a CodeBuild build/test and a manual production approval action
- C. Team-run scripts, no managed pipeline
- X. Other (please specify)

[Answer]: No CI platform — local builds only

---

## Q5. [Secrets] Where should the monolith's secrets (database credentials, JWT signing keys) live?

Context: the audit module inherits the monolith's secret handling; no audit-specific secret exists. The construction guardrail forbids hardcoding credentials.

- A. Managed secrets store: credentials and signing keys in a managed store (e.g. AWS Secrets Manager), read by the monolith at startup, rotation available
- B. Environment variables injected by the deployment platform, values managed outside the repo
- X. Other (please specify)

[Answer]: Plain env files (.env) per environment — simple, secrets on disk

---

## Q6. [Environments] Which environments should this workshop project run?

Context: the team practice is staging-on-merge with manual production approval; the audit unit's growth/partitioning triggers are only observable at realistic load.

- A. Two environments: staging (auto-deploy on merge) + production (manual approval)
- B. Three environments: dev + staging + production
- C. One environment only (staging doubles as production for the workshop)
- X. Other (please specify)

[Answer]: Staging only — pilot workshop; no production yet

---

## Q7. [CI/CD] Follow-up: how do merges to `main` get built, tested, and deployed to staging without a CI platform?

Context: your Q4 answer ("No CI platform — local builds only") conflicts with the affirmed team practices — "Linter runs in CI before merge; failure blocks the PR", "staging deployments trigger automatically on merge to `main`", and the project rule "NEVER bypass staging deployment gate". Pick how to resolve this.

- A. Minimal hosted CI (e.g. GitHub Actions single workflow): lint → test → deploy to staging on every merge to `main`; production never configured (staging-only project)
- B. Local deploy script run by a person on each merge (no CI): linter is run locally before merge instead of in CI — the team's "CI before merge" practice is deliberately relaxed for this workshop
- X. Other (please specify)

[Answer]: No CI platform — local builds only

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct