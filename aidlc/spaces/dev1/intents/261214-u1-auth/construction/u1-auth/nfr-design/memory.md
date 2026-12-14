<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T15:30:00Z — treated Q7's three-component split as the anchor for all five design docs; every pattern (cache, lockout, audit buffer, health) maps onto TokenService/CredentialService/TokenStore boundaries

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-14T15:30:00Z — no distributed cache or Redis in v1; Q3 rejected the new dependency and SL volumes (~2 GB) do not justify it

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-14T15:30:00Z — audit availability over audit completeness (Q4 ring buffer): auth stays up during audit outages, drops are counted and alerted instead of fail-closed

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-14T15:30:00Z — HPA/auto-scaler availability and Prometheus provisioning belong to Infrastructure Design (OQ-SC1, OQ-OD1)
