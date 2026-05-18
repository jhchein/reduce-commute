# Routing provider: Google Routes API

**Date:** 2026-05-05
**Status:** Accepted

## Context

The original implementation used Azure Maps Mobility (`atlas.microsoft.com/mobility/...`) for transit routing, with Azure Maps Search Fuzzy for geocoding. The Mobility service has since been removed from the Azure Maps catalog — it is not listed in the current Azure Maps services overview nor in the previous-releases table on Microsoft Learn. Bing Maps' transit API is also retired (free tier) or sunsetting on 2028-06-30 (enterprise), with Microsoft's official migration path pointing to Azure Maps Route Directions.

Azure Maps Route Directions, however, supports only car / truck / pedestrian / bicycle — **not public transit**. For Hamburg-based usage where the user rarely drives and public transport is the dominant mode, dropping transit fidelity defeats the purpose of the tool.

## Decision

Replace Azure Maps with **Google Routes API** (`Compute Routes Essentials` SKU) as the single routing and geocoding provider. Use it for transit, walking, and bicycling.

## Alternatives considered

- **Azure Maps Route Directions only.** Free under existing Azure subscription. Rejected because it has no transit mode, which is the user's primary travel mode.
- **Hybrid: Azure Maps for walking/bicycling + Google for transit.** Minimizes Google calls but doubles provider surface, doubles auth, and complicates failure modes. The cost saving is negligible at personal-use volumes (see "Consequences"), so the complexity is not justified.
- **HVV GEOFOX (Hamburg public transport API).** Free, no credit card, transit-accurate for Hamburg. Rejected as the primary provider because it would lock the tool to Hamburg and require a second provider for any non-transit modes. Kept as a candidate for later experimentation if Google quota or accuracy becomes a problem.
- **Self-hosted OpenTripPlanner with GTFS feeds.** Maximum control, no ongoing cost. Rejected as disproportionate to the project's scope (a personal city-comparison exercise).
- **OpenRouteService.** Free tier exists but does not support public transit routing.

## Consequences

- **Cost.** Google Routes "Compute Routes Essentials" includes 10,000 free billable events per month, then $5 per 1,000. A typical full run is approximately `len(potential_addresses) × len(typical_week destinations)` calls (e.g. 20 × 30 = 600), and the existing file-based cache in `data/cache/route_cache.json` makes repeat runs effectively free. The user's expected volume sits well inside the free tier.
- **Billing setup.** Google Cloud requires a billing account on file even to use the free tier. This is new operational surface compared to the Azure-only stack.
- **Secret handling.** A new API key (Google) replaces the Azure Maps `SECRETKEY`. Env-var name and storage convention to be decided in implementation.
- **Code rewrite.** `src/api_calls.py` is fully replaced. The `metroId` concept disappears (Google has no equivalent). The hardcoded `2020-01-06T08:00:00Z` reference time becomes a configurable departure/arrival time.
- **README correction.** The "Preparation → Azure Maps" section becomes incorrect and must be rewritten before users follow it.
- **Reversibility.** Switching providers later (e.g. to HVV GEOFOX or self-hosted OTP) is feasible because the routing layer is small and isolated to `src/api_calls.py`. The decision is "hard to reverse" mainly in that the code changes are non-trivial, not because of long-lived data dependencies.

## Future work

- Evaluate HVV GEOFOX as a Hamburg-specific transit source if Google quota, accuracy, or billing becomes a problem.
- Decide whether walking/bicycling should also be routed (multi-mode comparison) or whether transit alone is sufficient as the primary metric.
