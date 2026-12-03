# ADR-0005: Ingestion — Extracting data from sources

- **Status:** accepted
- **Date:** 2026-12-03

## Context

Pull data from API's, files and databases, directing it into the target storage, handling all kind of operations, such as pagination, exponential backoff for retries and incremental insertion.

## Decision

We'll use dlt, simpler because it's code that you can make quickly.

## Consequences

- Hands-on maintenance due to being your own code.
- Lose plug-n-play functionalities that others options already have.
