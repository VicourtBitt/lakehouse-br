# CLAUDE.md

Conventions for working on this repo with Claude Code.

## Purpose

This is a portfolio project. The owner must be able to explain every line in an interview,
so the split of work below matters more than speed.

## Who writes what

**Claude may write (owner reviews):**
- Docker Compose, Terraform, GitHub Actions and Makefile plumbing
- Test fixtures, data generators, scaffolding
- First drafts of documentation (the owner rewrites them)

**The owner writes (Claude reviews, explains, answers questions):**
- Data models, transformation logic and schema design
- Incremental loading, idempotency, merge/CDC and tuning logic
- ADRs in `docs/adr/`: they record the owner's reasoning

When asked to work on an owner-written area, explain and review instead of writing the solution,
unless the owner explicitly asks for code.

## Code style

- Python 3.12, formatted and linted with ruff; SQL linted with sqlfluff
- Modular code: small, single-purpose modules and functions
- Do not nest function definitions unless the inner function is reused; prefer module-level functions
- Type hints on public functions; docstrings only where intent is not obvious
- No secrets in code; read configuration from environment variables

## Workflow

- One ROADMAP item (GitHub issue) per session, one small commit or PR per item
- Reference the issue in the commit message (`Closes #12`)
- Every change comes with a test or a documented manual check
- Update [NEXT.md](NEXT.md) at the end of each session
