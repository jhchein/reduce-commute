# reduce-commute

Estimates monthly travel time from candidate home addresses to a user-defined set of recurring destinations using the Azure Maps routing API, and visualizes the results as bar charts.

## Stack

- Python 3.8 (conda environment `route-optimization`, see `environment.yml`)
- Libraries: `requests`, `pandas`, `altair`
- Azure Maps (Search Fuzzy, Mobility Metro Area, Mobility Transit Route; S1 plan); auth via `SECRETKEY` env var

## Agent context

Full project context lives in `project-spec/`:
- `project-spec/project.md` — goals, stack, non-goals
- `project-spec/constraints.md` — security, privacy, networking
- `project-spec/decisions/` — architecture decision records (date-organized)
- `project-spec/todos.md` — planning narrative

Domain vocabulary: `CONTEXT.md` at the repo root (created lazily when first term is resolved).

Issue tracker: GitHub Issues. Use `gh issue list/create/view`.
