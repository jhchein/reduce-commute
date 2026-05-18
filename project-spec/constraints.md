# Constraints

## Security

- Azure Maps subscription key is read from the `SECRETKEY` environment variable (`src/api_calls.py`). README also mentions `.env` file usage with VS Code.
- `.env`, `*cache.json`, and `result*.json` are gitignored (`.gitignore`).
- No other authentication, authorization, or secret-handling controls are documented. _TBD_ whether additional security requirements apply.

## Privacy

The repository processes user-supplied home and destination addresses (`data/potential_addresses.json`, `data/typical_week.json`) and sends them to Azure Maps. Cached positions and routes are written to `data/cache/positions_cache.json` and `data/cache/route_cache.json` (gitignored).

No further privacy policy or data-handling rules are documented. _TBD_.

## Networking

- Outbound HTTPS calls to `atlas.microsoft.com` (Azure Maps).
- No proxy, retry, rate-limit, or timeout configuration is present in the code.
- _TBD_ whether any networking restrictions apply.
