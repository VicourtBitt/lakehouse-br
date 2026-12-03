# ADR-0001: Storage — Using MinIO (legacy open-build) or AWS S3

- **Status:** accepted
- **Date:** 2026-12-03

## Context

As per usual, we need to choose some Object Storage for our pipeline, them being:
- AWS S3 (paid, but has a free tier up to $100 usage), common market choice;
- MinIO (was OpenSource, could be removed from public in some time), mostly free and is compatible with S3-API, which is useful and catchy for us.

## Decision

We'll use a older version of MinIO considering that creating the whole setup for AWS at this moment will give little to no reward basically right now, but when we enter the cloud phase, AWS will be the handy choice here.

## Consequences

- Obviously, we'll lose some functionalities, such as every menu that has been - removed after the MinIO image start leaving the OpenSource scenario.
- Easier to setup locally and even inside a on-premise infrastructure.
- Support for new vulnerability patches is non-existant right now;
