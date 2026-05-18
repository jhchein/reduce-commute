# Departure time configuration: time-of-day buckets with per-appointment override

**Date:** 2026-05-05
**Status:** Accepted

## Context

The original code hardcoded `time="2020-01-06T08:00:00Z"` (a Monday morning) in `src/api_calls.py`, applied to all routing calls. The README flagged this as a known bug. Under Google Routes ([2026-05-05/routing-provider](./routing-provider.md)), the issue becomes acute:

- Google Routes requires a wall-clock `departureTime` or `arrivalTime` for `TRANSIT` mode (RFC 3339).
- If unspecified, it defaults to the time the request was made — running the tool at 1 AM produces nonsense transit times.
- There is no "time-agnostic best case" mode for transit. `staticDuration` exists only for `DRIVE`.
- Travel time varies materially by time of day (peak vs. off-peak) and day of week (weekday vs. weekend).
- Time anchor must fall in the window: 7 days before now to 100 days after now.

A single global time fits poorly because real appointments span morning commutes, evening gym sessions, and weekend visits.

## Decision

`data/typical_week.json` declares `departure_time` per appointment using **time-of-day buckets**, with optional per-appointment override.

Buckets are defined once in a global config (e.g. `data/config.json`):

```json
{
  "buckets": {
    "weekday_morning": "TUE 08:00",
    "weekday_evening": "TUE 18:00",
    "weekend": "SAT 11:00"
  },
  "default_bucket": "weekday_morning"
}
```

Each appointment in `typical_week.json` may set:
- `bucket: "weekend"` — selects a named bucket; or
- `departure_time: "FRI 14:30"` — explicit override (escape hatch); or
- nothing — uses `default_bucket`.

Bucket strings and overrides use a compact day+time format (e.g. `"TUE 08:00"`). The tool resolves these to a concrete RFC 3339 timestamp at run time by mapping to the next matching weekday from the current date, ensuring the timestamp falls within Google's 100-day forward window.

Times are interpreted in the user's local timezone (Europe/Berlin for Hamburg). Timezone is configurable.

## Alternatives considered

- **B: per-appointment explicit `departure_time` only.** Most precise but verbose; the same time string is repeated across many appointments. Rejected as more configuration burden than the precision warrants.
- **D: pure buckets, no per-appointment override.** Simpler, but no escape hatch for the awkward case (night shift, atypical schedule). Rejected because the override costs almost nothing to implement and removes a future point of friction.
- **E: hardcoded global time, defer the fix.** Rejected — this is exactly the bug the modernization is meant to fix.
- **Single canonical time computed for the next "typical Tuesday."** Doesn't address weekend or evening appointments.

## Consequences

- **Schema additions to `typical_week.json`:** optional `bucket` and `departure_time` fields per appointment.
- **New file `data/config.json`:** holds bucket definitions, default bucket, and timezone. Out of scope of `typical_week.json` because buckets are scenario-wide, not appointment-specific.
- **Round-trip symmetry preserved.** Existing code multiplies by `2` for return trips. The same `departure_time` is used for both directions. This is a deliberate approximation: return trips usually happen at a different time of day, but refining outbound/return asymmetry doubles API calls for a second-order effect. Decided 2026-05-05 to keep symmetric; revisit only if a specific appointment's results look obviously wrong.
- **Cache key includes time bucket / departure_time.** Different buckets for the same O/D/mode produce different routes and must not collide.
- **Sampling (querying multiple times near the configured one and taking the min) is not part of this decision.** Tracked as a future enhancement if schedule-grid noise becomes a problem in practice.
- **Time anchor freshness.** Resolved timestamps are relative to "now" (next matching weekday). Cache entries become stale if reused weeks later, but route times are stable enough at bucket granularity that occasional cache invalidation is acceptable. A cache TTL is out of scope for this ADR.
