# ADR-0004: Engine — Tool that executes the SQL

- **Status:** accepted
- **Date:** 2026-12-03

## Context

Reads files through the catalog, querying and returning the results, only computes data.

## Decision

We'll go with Trino, good to query a bunch of data sources.

## Consequences

- Lose the capability of running heavy etl pipelines.
- Can query multiple different sources joining their info.
- Low latency.
