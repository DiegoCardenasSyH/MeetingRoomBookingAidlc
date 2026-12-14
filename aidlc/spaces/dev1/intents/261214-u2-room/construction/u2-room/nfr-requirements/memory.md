<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
- 2026-12-14T19:47:28Z — derived NFR IDs follow the parent's sub-numbering (NFR1.4, NFR2.8–2.12, NFR3.3–3.5, NFR4.2); upstream NFRs owned by other units (booking endpoints, audit, security headers) are marked N/A in traceability rather than restated here

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
- 2026-12-14T19:47:28Z — chose clamp-to-100 over 400-reject for oversized pageSize (Q2): friendlier for the pilot UI; the empty-page-beyond-last rule keeps clients from treating the clamp as a fault

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
