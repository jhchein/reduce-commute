# Travel modes: per-destination mode list with minimum-time selection

**Date:** 2026-05-05
**Status:** Accepted

## Context

The user is not locked to Hamburg. Candidate origins range from dense urban (Hamburg) to small towns (Pinneberg, Lüneburg, Löhne) to rural (Lüneburger Heide, parts of Denmark). Travel-mode realism varies by both origin and destination:

- In Hamburg, transit dominates and the user rarely drives.
- For short trips (~1km), transit time is misleading because waiting and transfers dwarf the actual journey; walking is the realistic mode.
- From a rural origin, transit may be unavailable or impractical, and the user has stated "in rural areas, we'll have a car anyways."

A single fixed mode (transit-only) cannot serve all three regimes. The original code did not model travel mode at all — it relied on Azure Maps Mobility transit, which has since been removed (see [2026-05-05/routing-provider](./routing-provider.md)).

## Decision

Each entry in `data/typical_week.json` declares an ordered list of **acceptable travel modes** for that appointment. For each origin/destination pair, the tool queries Google Routes for every listed mode and uses the **minimum travel time**.

Mode strings follow the Google Routes API vocabulary: `TRANSIT`, `WALK`, `DRIVE`, `BICYCLE`, `TWO_WHEELER`.

Default when a destination omits the field: `["TRANSIT", "WALK"]`.

Per-destination mode lists are scenario-agnostic — the same `typical_week.json` is evaluated against every candidate origin. The mode list expresses "modes the user is willing to use to reach this destination," not "modes that work from this origin." For rural candidate origins, the user adds `DRIVE` to the list of any destination they'd be willing to drive to (typically all of them).

## Alternatives considered

- **D1: Single mode per destination, fixed.** Simpler config but mismatches reality when the same `typical_week` is evaluated against urban vs. rural origins. The mode that's right for "work" depends on where you live, not where work is.
- **D2: Mode per (origin, destination) pair.** Most accurate. Rejected as combinatorial — N candidate addresses × M destinations × mode config quickly becomes unmanageable for a personal exercise. The user can approximate D2 by maintaining separate `typical_week.json` files per scenario if needed.
- **B (transit + walk minimum, no per-destination control).** Works for Hamburg-only use, breaks for rural origins where transit is absent.

## Consequences

- **Schema change.** `typical_week.json` gains an optional `modes: [str]` field per appointment. Existing files without the field default to `["TRANSIT", "WALK"]`.
- **Call volume.** Per O/D pair, calls = `len(modes)`. Typical config is 2 modes per appointment. Existing `data/cache/route_cache.json` absorbs repeat runs.
- **Cache key.** The cache must include mode in the key. Today's `route_cache[address_1][address_2]` flat structure becomes `route_cache[address_1][address_2][mode]`. Old cache files are invalidated on first run.
- **"No route found" semantics.** With multiple modes per destination, transit may legitimately return no route in rural areas while walking returns a multi-hour result. The tool needs an explicit policy for unavailable modes (do not silently substitute `fallback_minutes=30` as the original code does). Decision deferred to a separate ADR.
- **Mode choice is the user's, not the tool's.** The tool does not infer "this destination is too far to walk" — if the user includes `WALK` for a 50km trip, the tool will report a 10-hour walk. Trusting the user's mode list keeps the tool simple and predictable.
