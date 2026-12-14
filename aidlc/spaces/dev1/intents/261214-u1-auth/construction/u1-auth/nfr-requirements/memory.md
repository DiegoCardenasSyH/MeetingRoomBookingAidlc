<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
2026-12-14T10:30:00Z — Q1 (10 ms token validation) interpreted as p99 target for in-process HS256 validation; aligns with Contract 1 (5s timeout budget) and NFR1.1/NFR1.2 adapted for auth
2026-12-14T10:30:00Z — Q2 (50 concurrent sessions) mapped directly to NFR1.3 (50 concurrent users) for pilot scale; growth projections added for 6/12/24 months
2026-12-14T10:30:00Z — Q3 (90-day JWT key rotation) interpreted as quarterly rotation with blue/green deploy using overlapping secrets; no downtime required
2026-12-14T10:30:00Z — Q4 (90-day auth log retention) applied to both application logs and audit logs; GDPR erasure/access rights added
2026-12-14T10:30:00Z — Q5 (PostgreSQL) confirmed as monolith DB choice; ACID for user/refresh token; sync replication for durability
2026-12-14T10:30:00Z — Q6 (lockout after 5 failures) implemented as per-employee counter with 15-min TTL; Redis or User table storage TBD
2026-12-14T10:30:00Z — Q7 (Metrics + logs only) means no distributed tracing for pilot; OpenTelemetry deferred

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
2026-12-14T10:35:00Z — Added token validation cache (5 min TTL) and user lookup cache (10 min TTL) despite stateless JWT validation; justified by 10 ms p99 target and DB load reduction
2026-12-14T10:35:00Z — Included bcrypt native (@node-rs/bcrypt) over pure JS; deviates from "no native deps" preference but required for login burst performance
2026-12-14T10:35:00Z — Deferred distributed tracing (Q7) but structured logs include trace_id/span_id fields for future adoption

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
2026-12-14T10:40:00Z — Chose 10 ms p99 validation target over 5 ms (Q1 option A); 10 ms allows logging/auditing overhead while still meeting Contract 1 5s timeout budget
2026-12-14T10:40:00Z — Chose 90-day JWT rotation (Q1 option B) over 30-day; lower operational overhead, acceptable risk for pilot scope
2026-12-14T10:40:00Z — Chose lockout (Q6 option A) over no-lockout; brute-force protection outweighs UX friction for pilot
2026-12-14T10:40:00Z — Chose Metrics + Logs (Q7 option B) over Metrics only; structured logs essential for auth debugging and audit correlation
2026-12-14T10:40:00Z — Chose Fastify over Express; 2-3x throughput critical for 10 ms p99 validation target at 500 req/sec

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
2026-12-14T10:45:00Z — OQ-P1: Exact bcrypt cost factor for production (current: 12) — validate in Performance Validation stage
2026-12-14T10:45:00Z — OQ-P2: JWT secret rotation without downtime — overlapping secrets blue/green
2026-12-14T10:45:00Z — OQ-P3: Connection pool sizing under burst login (shift start) — validate with load test
2026-12-14T10:45:00Z — OQ-S1: Exact password policy regex — configure at deploy
2026-12-14T10:45:00Z — OQ-S2: IP hashing algorithm for audit logs (SHA-256 with salt?) — decide in NFR Design
2026-12-14T10:45:00Z — OQ-S3: JWT secret rotation procedure (90 days) — blue/green with overlapping secrets
2026-12-14T10:45:00Z — OQ-S4: Lockout storage — User table vs Redis (multi-instance) — decide in NFR Design
2026-12-14T10:45:00Z — OQ-C1: When to introduce PgBouncer — at 25 DB connections?
2026-12-14T10:45:00Z — OQ-C2: Redis for distributed lockout/cache — at 4+ replicas?
2026-12-14T10:45:00Z — OQ-C3: Async audit logging — at 10k events/day?
2026-12-14T10:45:00Z — OQ-C4: bcrypt cost factor adjustment at scale — reduce to 10?
2026-12-14T10:45:00Z — OQ-C5: Token validation cache TTL tuning — 5 min default, adjust based on revocation needs
2026-12-14T10:45:00Z — OQ-R1: Exact RTO for region failover — depends on cloud provider, validate in NFR Design
2026-12-14T10:45:00Z — OQ-R2: Audit log buffering strategy — in-memory vs local disk vs sidecar
2026-12-14T10:45:00Z — OQ-R3: JWT secret rotation without downtime — overlapping secrets (old + new valid for 15 min)
2026-12-14T10:45:00Z — OQ-R4: bcrypt cost factor vs availability tradeoff — lower cost for higher throughput at scale?
2026-12-14T10:45:00Z — OQ-O1: Exact logging library / framework — decide in NFR Design
2026-12-14T10:45:00Z — OQ-O2: Centralized logging destination — infra decision
2026-12-14T10:45:00Z — OQ-O3: Metrics export format (Prometheus / OpenTelemetry) — align with platform
2026-12-14T10:45:00Z — OQ-O4: IP hash salt rotation — periodic? per deploy?
2026-12-14T10:45:00Z — OQ-O5: DEBUG log sampling rate for token validation — 10% default, tune?
2026-12-14T10:45:00Z — OQ-T1: Exact Node.js version pin (20.x LTS) — confirm in Contract Design
2026-12-14T10:45:00Z — OQ-T2: @node-rs/bcrypt platform support — verify prebuilt binaries
2026-12-14T10:45:00Z — OQ-T3: Fastify rate limit plugin vs custom middleware
2026-12-14T10:45:00Z — OQ-T4: JWT secret rotation migration strategy (90 days) — overlapping secrets in config
2026-12-14T10:45:00Z — OQ-T5: Testcontainers vs local PostgreSQL for CI — decide in NFR Design
