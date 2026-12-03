# lakehouse-br

Open-data lakehouse for Brazilian public data: dlt → Apache Iceberg on MinIO → dbt on Trino → Airflow → Metabase.

> **Status:** in progress. See [ROADMAP.md](ROADMAP.md) for phases and progress.

## What this is

Batch pipeline that ingests Brazilian open data (ANP fuel prices, BCB macro series, IBGE municipalities) into Iceberg tables, models them as a star schema with dbt, orchestrates everything with Airflow, and serves dashboards in Metabase. Built to be reproducible from a clean clone.

## Architecture

_Diagram coming with Phase 0._

## Stack

| Layer | Choice |
| --- | --- |
| Object storage | MinIO (local), AWS S3 (cloud phase) |
| Table format / catalog | Apache Iceberg + Project Nessie |
| Query engine | Trino (DuckDB for local dev) |
| Ingestion | dlt |
| Transformation | dbt Core (dbt-trino) |
| Orchestration | Airflow 3 + Astronomer Cosmos |
| Quality | dbt tests, model contracts, Elementary |
| BI | Metabase |
| CI / infra | GitHub Actions, Docker Compose, Terraform |

## Quickstart

_Coming with Phase 0._

## Design decisions

Recorded as ADRs in [docs/adr](docs/adr/).

## How this was built

Infrastructure scaffolding was done with help from Claude Code; data modeling, pipeline logic and design decisions are my own. See [CLAUDE.md](CLAUDE.md) for the working agreement.
