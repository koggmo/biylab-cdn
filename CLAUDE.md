# CLAUDE.md

## Project Overview

biylab-cdn is a unit of the [biylab](https://github.com/koggmo/biylab) project. Students build a CDN caching proxy from scratch to learn HTTP caching, cache invalidation, and cache storage design.

## Module

- Python package: `cdn_proxy`
- Source: `python/src/cdn_proxy/`
- Tests: `python/tests/`

## Setup

```bash
cd python
uv sync          # install dependencies
```

## Run

```bash
cd python
uv run python -m cdn_proxy
```

## Test

```bash
cd python
uv run pytest
```

## Lint

```bash
cd python
uv run ruff check .
uv run ruff format --check .
```

## Conventions

- README and documentation: English
- Commit messages: [Conventional Commits](https://www.conventionalcommits.org/)
- Branch strategy: GitHub Flow -- feature branches from `main`, squash merge via PR
- Branch naming: `feat/`, `fix/`, `docs/`, `refactor/` prefixes
- `main` is protected: PR required, CI must pass, review required
