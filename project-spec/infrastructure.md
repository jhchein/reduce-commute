# Infrastructure

Cloud and IaC conventions.

## Cloud resources

- Azure subscription (per README).
- Azure Maps account, S1 plan (per README; required for routing endpoints).

No IaC (Bicep, Terraform, ARM) is present in the repository. Resource creation is described only as manual steps in the README.

## Local environment

- Conda environment defined in `environment.yml` (name: `route-optimization`, Python 3.8).
- README notes the environment "should be slimmed down."
- `SECRETKEY` env var or `.env` file (per README).

_TBD_: whether migration to `uv` / `pyproject.toml` is intended.
