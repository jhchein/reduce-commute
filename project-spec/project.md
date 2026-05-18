# Project

## Goals

Estimate monthly travel time from each candidate home address in `data/potential_addresses.json` to a user-defined set of recurring destinations (work, gym, etc.) described in `data/typical_week.json`, using the Azure Maps routing API. Output is written to `data/result.json` and visualized as bar charts in `data/viz/*.html` (`total_time.html`, `monthly_split.html`).

Per the README, the question being answered is: "where's the best place to live within a city" with respect to commute and travel time across a typical week.

## Stack

- Python 3.8 (per `environment.yml`)
- Conda environment `route-optimization` (`environment.yml`)
- Dependencies in use by source code: `requests`, `pandas`, `altair`
- Azure Maps APIs:
  - Search Fuzzy (`atlas.microsoft.com/search/fuzzy/json`, api-version 1.0)
  - Mobility Metro Area (`atlas.microsoft.com/mobility/metroArea/id/json`, api-version 1.0)
  - Mobility Transit Route (`atlas.microsoft.com/mobility/transit/route/json`, api-version 1.0)
- Azure Maps S1 plan required (per README) for routing
- Authentication: subscription key via `SECRETKEY` environment variable (`src/api_calls.py`)

## Non-goals

The README lists the following explicit limitations of the current implementation (recorded as facts about scope, not aspirations):

- Means of travel (e.g. bike vs. transit) is not differentiated.
- Number of legs/stops per route is not weighted.
- Grid search of a city / heatmap visualization — _not implemented_.
- Maximum search radius for some searches — _not implemented_.
- Generic search (e.g. nearby cafes with 3+ stars) — _not implemented_.
- User-configurable trip times — _not implemented_; all trips are calculated for `2020-01-06T08:00:00Z` (hardcoded in `src/api_calls.py`).
- Environment slimming — README notes this as outstanding.

Whether any of the above are intended as future scope vs. permanently out of scope is _TBD_.
