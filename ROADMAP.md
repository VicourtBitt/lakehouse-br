# Roadmap: lakehouse-br

Each phase is a GitHub milestone and each task is an issue. Tick the boxes here as issues close.

## Phase 0: setup and stack (Week 1)

- [x] Create README skeleton and ADR-001 recording the stack choices
- [ ] Add pre-commit with ruff and sqlfluff, plus a Makefile (`make up`, `make run`, `make test`)
- [ ] Write a Docker Compose file with MinIO, Nessie and Trino
- [ ] Confirm the data sources' formats, update frequency and licences

**Done when:** `make up` starts the stack and Trino can create and query an empty Iceberg table.

## Phase 1: ingestion into bronze (Weeks 2–3)

- [ ] Build dlt sources for BCB, ANP and IBGE, with date-based incremental loading
- [ ] Land raw data as Iceberg tables in a `bronze` namespace, with load metadata columns
- [ ] Backfill at least 3 years of history
- [ ] Write pytest tests for each source using recorded responses

**Done when:** Running a pipeline twice adds no duplicate rows, and a failed run can be re-run safely.

## Phase 2: modeling with dbt (Weeks 4–5)

- [ ] Set up dbt-trino with staging, intermediate and marts layers
- [ ] Build the star schema: `fct_fuel_price_weekly`, `fct_macro_daily`, `dim_municipality`, `dim_date`
- [ ] Make the large fact tables incremental
- [ ] Add generic tests (unique, not_null, relationships, accepted ranges) and generate dbt docs

**Done when:** `dbt build` passes from scratch and the lineage graph appears in the docs site.

## Phase 3: orchestration and dashboard (MVP) (Weeks 6–7)

- [ ] Write Airflow 3 DAGs with data-aware scheduling so dbt runs after ingestion
- [ ] Render dbt models as Airflow tasks with Cosmos
- [ ] Add retries and a failure alert (email or Slack callback)
- [ ] Build a Metabase dashboard and export it to the repo

**Done when:** A fresh clone runs end to end with one command, and the README shows a dashboard screenshot.

## Phase 4: quality and observability (Weeks 8–9)

- [ ] Add dbt model contracts on the marts and source freshness checks
- [ ] Add dbt unit tests for the trickiest transformations
- [ ] Set up an Elementary report for test results and volume anomalies
- [ ] Break a source on purpose and document which alerts fire

**Done when:** A broken or late source fails loudly with a clear alert instead of silently loading bad data.

## Phase 5: CI/CD and cloud (Weeks 10–12)

- [ ] Add GitHub Actions for lint, pytest and a slim `dbt build` of modified models only
- [ ] Write Terraform for S3 buckets and IAM, with remote state
- [ ] Run the pipeline against S3 once and record the monthly cost estimate
- [ ] Write ADRs for the main decisions (Iceberg vs Delta, Trino vs DuckDB)

**Done when:** Every pull request shows green checks, and `terraform apply` rebuilds the cloud storage from zero.

## Phase 6: write-up (Week 13)

- [ ] Finish the README: architecture diagram, dashboard screenshot, quickstart, measured numbers
- [ ] Publish a post explaining one hard problem solved in this project

**Done when:** Someone can understand, run and evaluate the project from the README alone.
