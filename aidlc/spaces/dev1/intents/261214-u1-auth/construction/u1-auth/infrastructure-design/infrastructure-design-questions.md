# Infrastructure Design Questions — u1-auth (AuthUnit)

> Stage: infrastructure-design | Unit: u1-auth | Kind: service
> Source: nfr-design artifacts (performance-, security-, scalability-, reliability-, observability-design, logical-components), components.md, functional-spec.md, contract-summary.md

These questions resolve the deployment and platform decisions left open by NFR Design (OQ-LC1, OQ-SC1, OQ-OD1, OQ-RD1 and the infrastructure bridge list). Answer each to shape infrastructure-specification, monitoring-design, and cicd-pipeline.

---

## Q1 — Deployment platform (OQ-LC1, OQ-SC1)

Where does the AuthUnit (and the monolith containing it) run? Teams Across Repos: the code repo is independent of this workspace.

Options:
- Docker containers on a managed cloud service (e.g., ECS Fargate / Cloud Run) — replicas, health probes, and env config map directly to the NFR design
- Docker containers on a single VM/host (docker-compose) — workshop-minimal; health probes and multi-replica handled manually
- Bare Node.js process on a VM (PM2/systemd) — no containerization; simplest, weakest parity

**Answer:** Docker containers on a single VM/host (docker-compose) — workshop-minimal; health probes and multi-replica handled manually

---

## Q2 — Environments (team practice: staging on merge, production manual gate)

Which environments exist?

Options:
- Staging + production — matches the team's affirmed deployment practice
- Staging only — pilot workshop; no production yet
- Dev + staging + production — full parity chain

**Answer:** Staging only — pilot workshop; no production yet

---

## Q3 — Database provisioning (Q5: PostgreSQL, SL3.1 sizing)

How is PostgreSQL provisioned?

Options:
- Managed cloud PostgreSQL (e.g., RDS/Cloud SQL), multi-AZ, automated backups + PITR — matches RL3.1/RL4.1 DR objectives
- Self-hosted PostgreSQL container with volume backups — cheap; DR objectives downgraded to manual restores
- File-based/embedded PostgreSQL for pilot only — dev parity only; not production-viable

**Answer:** Self-hosted PostgreSQL container with volume backups — cheap; DR objectives downgraded to manual restores

---

## Q4 — Metrics & logs platform (Q5 pull model: /metrics scrape + stdout logs; OQ-OD1)

Where do the scraped metrics and collected logs land?

Options:
- Cloud-native (CloudWatch/Prometheus managed, CloudWatch Logs/Cloud Logging) — least setup on a cloud platform
- Self-hosted Prometheus + Loki alongside the app — platform-neutral, more operational load
- Logs to stdout only, metrics scraped but stored nowhere persistent — workshop-minimal, alerts impossible

**Answer:** Self-hosted Prometheus + Loki alongside the app — platform-neutral, more operational load

---

## Q5 — CI/CD platform (team practice: GitHub Flow, PRs to main; linter/type-check gates)

Where does the pipeline run and how does it deploy?

Options:
- GitHub Actions — build, test (unit+integration), lint/type-check, then deploy to staging on merge to main; production manual approval gate
- GitHub Actions for CI, manual deploy script for CD — pipeline stops at artifacts
- No CI platform — local builds only

**Answer:** No CI platform — local builds only

---

## Q6 — Secrets management (SD3.1: JWT_SECRETS, DATABASE_URL in env)

How are runtime secrets injected?

Options:
- Platform secret manager (Secrets Manager / SSM / platform env injection) with deploy-time injection into env vars — matches design; rotation via the Q2 overlapping-secrets procedure
- Plain env files (.env) per environment — simple, secrets on disk
- Encrypted env files in the repo — versioned but key management is on the team

**Answer:** Plain env files (.env) per environment — simple, secrets on disk

---

## Q7 — Cross-region DR (OQ-RD1)

Is cross-region disaster recovery in scope for v1?

Options:
- No — single-region with multi-AZ DB failover (RTO < 30 min) — matches workshop scope; RL4.1 region row accepted as out of v1
- Yes — cross-region DB replica + deployable IaC in a second region
- Undecided — document the gap and decide before production

**Answer:** No — single-region, single VM; DR downgraded per follow-up choice 1: manual volume restores, RTO measured in hours; RL4.1 objectives recorded as NOT met in v1 with this reason (no multi-AZ failover possible on the chosen platform)

---

## Consolidated Summary Confirmation

Please confirm the consolidated summary of your answers above is correct.

- Looks correct
- Request changes

[Answer]: Looks correct
