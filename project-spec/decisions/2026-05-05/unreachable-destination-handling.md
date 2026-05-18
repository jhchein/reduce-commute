# Unreachable destination handling: graceful abort, preserve cache

**Date:** 2026-05-05
**Status:** Accepted

## Context

Under [2026-05-05/travel-modes](./travel-modes.md), each destination declares an ordered list of acceptable travel modes. With a non-empty mode list including realistic options for the origin (e.g. `DRIVE` for rural origins, `WALK` for urban short trips), at least one mode is expected to return a route in practice.

The original code has two related defects:
1. When Azure Maps returned no route, `get_shortest_travel_time` silently substituted `fallback_minutes=30 * 60`, masking failures as plausible 30-minute trips.
2. The `route_cache` and `positions_cache` are only written at the end of a successful `main` run. A crash mid-run discards every successful API call from that run.

Both behaviors are unacceptable under the new design: failures are more visible and more legitimate (rural transit gaps, border cases), and rerunning a partially-succeeded session should not pay for the same calls twice.

## Decision

When all modes for a (origin, destination) pair return no route:

1. **Abort the run** with a clear error identifying the origin, destination, and modes attempted.
2. **Persist all caches** (`positions_cache.json`, `route_cache.json`) before exiting, so successful calls from the aborted run are not lost.
3. Do **not** emit a partial `result.json` for the aborted origin. The user fixes the mode list (e.g. adds `DRIVE`) and re-runs; cached successful calls make the retry effectively free.

The expectation is that at least one mode in any reasonable mode list will succeed: `DRIVE` works essentially everywhere Google Routes has road data, and `WALK` works wherever there's a path. A failure of all modes signals a misconfigured destination (typo, ambiguous address, mode list missing realistic options) rather than a transient error.

## Alternatives considered

- **Skip the unreachable destination, keep the origin in the result.** Rejected: produces apples-to-oranges totals across origins and replicates the silent-failure mode of the original `fallback_minutes=30`.
- **Per-appointment "must reach" / "skip if unreachable" flag.** Rejected as premature configuration burden. The user can remove a destination from `typical_week.json` if they want to ignore it.
- **Retry with an exponential backoff before declaring failure.** Out of scope for this decision; transient API failures are a separate concern from "no route exists."

## Consequences

- **Cache writes move out of `main`'s happy path.** They must run on both success and abort. Cleanest implementation: write caches in a `finally` block, or persist incrementally after each successful call.
- **Single mode failures are tolerated silently.** If `TRANSIT` returns no route but `WALK` succeeds, the walk time is used and no warning is emitted. This is a deliberate choice — it's exactly what the mode list semantics promise. (A future enhancement could log skipped modes for transparency.)
- **No `fallback_minutes` parameter.** It is removed from the codebase.
- **The `False` return value pattern** in `get_route_time` and `get_routes_from_azure_maps` is replaced with explicit raised exceptions, so failures cannot silently flow into `mean()` or `min()` calls.
