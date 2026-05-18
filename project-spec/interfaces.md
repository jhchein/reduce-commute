# Interfaces

API and auth contracts (signatures only — no implementation details).

## External: Azure Maps (consumed)

Authentication: `subscription-key` query-string parameter, sourced from env var `SECRETKEY`.

- `GET https://atlas.microsoft.com/search/fuzzy/json?api-version=1.0&query=<address>[&lat=&lon=&radius=]`
  Returns position (`lat`, `lon`) of the first result.
- `GET https://atlas.microsoft.com/mobility/metroArea/id/json?api-version=1.0&query=<lat>, <lon>&queryType=position`
  Returns `metroId` for a coordinate.
- `GET https://atlas.microsoft.com/mobility/transit/route/json?api-version=1.0&metroId=<id>&origin=<lat>, <lon>&originType=position&destination=<lat>, <lon>&destinationType=position&time=<iso8601>&timeType=arrival`
  Returns transit route candidates with `travelTimeInSeconds`.

Source: `src/api_calls.py`.

## Internal: file-based data contracts

Inputs (hand-edited):
- `data/potential_addresses.json` — list of candidate home addresses (strings).
- `data/typical_week.json` — mapping of appointment name → `{ addresses: [str], times_per_week: number, take_all?: bool, ambiguous_locations?: bool }`.

Outputs:
- `data/result.json` — `{ origin: { appointment: hours_per_month, ..., "total time": hours_per_month } }`.
- `data/viz/total_time.html`, `data/viz/monthly_split.html` — Altair bar charts.

Caches:
- `data/cache/positions_cache.json`
- `data/cache/route_cache.json`

## Internal: Python functions

Defined in `src/main.py`:
- `get_route_time(address_line_1, address_line_2, ambiguous=False, max_distance=None)`
- `get_position(address_line, lat=None, lon=None, metro_id=None, radius=None, ambiguous=False)`
- `get_shortest_travel_time(origin, appointment_details, fallback_minutes=30)`
- `estimate_traveltime_for_address(origin, typical_week)`

Defined in `src/api_calls.py`:
- `get_metro_id(lat, lon)`
- `get_position_from_azure_maps(address_line, lat=None, lon=None, metro_id=None, radius=None)`
- `get_routes_from_azure_maps(origin_lat, origin_lon, destination_lat, destination_lon, time="2020-01-06T08:00:00Z", metro_id=3300)`

No package metadata (`pyproject.toml`, `setup.py`) is present; the codebase is run as scripts.
