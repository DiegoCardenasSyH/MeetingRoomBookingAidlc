<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T21:20:45Z — u4-booking inherits the u1-auth platform decisions wholesale (docker-compose on one VM, shared PostgreSQL container, shared Prometheus/Loki/Grafana, staging-only, no CI); unit-specific infrastructure is only the booking-side schema, its explicit migration step, and app-edge per-user rate limiting riding the existing auth middleware; Q2 records a deviation from BR4.4's literal gateway placement because only the app holds the JWT identity.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-14T21:23:15Z — rate-limit enforcement moved from BR4.4's literal gateway to the app-edge auth middleware (Q2): per-user limits need the JWT identity only the app holds; a proxy-side JWT parser would add the second validation semantic the security design ruled out. Recorded as a deviation with the proxy keeping a coarse IP flood guard.
- 2026-12-14T21:23:15Z — monitoring inherits the u1-auth stack with no booking alert rules and no histograms, matching this unit's observability design rather than u1-auth's richer monitoring: the pilot chose counters + dashboards only, and the metrics are emitted now so later rules need no code change.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-14T21:23:15Z — when production is added, the shared-instance connection budget (pool 10 vs other units) and the multi-replica path need one joint review (OQ-ID4, mirrors u1-auth's OQ-ID1/OQ-ID2).
