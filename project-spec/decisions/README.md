# Architecture Decision Records

ADRs are date-organized: `YYYY-MM-DD/slug.md`.

Each ADR records a decision that was hard to reverse, surprising without context, and the result of a real trade-off. See `docs/agents/domain.md` for the three-gate rule.

## Index

- [2026-05-05/routing-provider](2026-05-05/routing-provider.md) — Google Routes API replaces Azure Maps as the single routing/geocoding provider.
- [2026-05-05/travel-modes](2026-05-05/travel-modes.md) — Per-destination mode list with minimum-time selection.
- [2026-05-05/unreachable-destination-handling](2026-05-05/unreachable-destination-handling.md) — Graceful abort with preserved cache when all modes fail for a destination.
- [2026-05-05/departure-time-configuration](2026-05-05/departure-time-configuration.md) — Time-of-day buckets with per-appointment override.
