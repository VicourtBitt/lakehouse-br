# ADR-0002: Table Format — Integrating those Files

- **Status:** accepted
- **Date:** 2026-12-03

## Context

Initially, we had two possible candidates for this "role", them being: Apache Iceberg and Delta Lake. As most of those files are Parquet files, we need to establish a table format to be capable of reading them and their metadata, that would make us capable of doing ACID transactions and operations on top of'em.

## Decision

We'll go with Apache Iceberg, as it's supported by most engines.

## Consequences

- We'll not be with the strongest product of this ecosystem (Delta Lake from Databricks)
- Mostly engine-neutral and catalog-agnostic, working with nearly everything.
- Hands-on maintenance due to not having a bigger platform behind it.
