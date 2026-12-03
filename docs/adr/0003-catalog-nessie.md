# ADR-0003: Catalog — Table Directory

- **Status:** accepted
- **Date:** 2026-12-03

## Context

Which tool we'll use to handle the metadata, atomic commits and talk with the engine.

## Decision

We'll use Project Nessie, as it handles data with git-like branches.

## Consequences

- Leaving a heavy and governance-centralized ecossystem to work with a lightweight versioned catalog.
- Can be self-hosted anywhere, locally or on cloud if needed.
- Focus only on Iceberg.
