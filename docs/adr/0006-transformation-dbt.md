# ADR-0006: Transformation — Raw Data → Reports and Models

- **Status:** accepted
- **Date:** 2026-12-03

## Context

Getting raw/stg data (bronze), turning them into dim/int with cleaned/normalized data (silver) and specializing it further with fct/rpt/marts (business models), doing ELT.

## Decision

Going with dbt Core, plain SQL with Jinja Templates, auto-tests, documentation and tracking, runs the SQL into the engines (like Trino with dbt-trino).

## Consequences

- Easier to setup
- Relies on external orchestrators
- Higher cost for computing and storage
- Manual incrementations
