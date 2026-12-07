# 0001: Repository layout and tooling

- **Status:** Accepted
- **Date:** 2026-12-07

## Context

The project covers 30 exam task statements in 5 domains plus 4 labs. Each task must be self-contained enough to
read and run on its own (portfolio value), yet share one toolchain so standards stay consistent.

## Decision

1. **Layout by exam domain:** `phases/0N-<domain>/<id>-<slug>/` for tasks and `labs/exN-<slug>/` for exercises.
   This mirrors the exam guide 1:1, so any task is easy to find from its ID.
2. **Folders are created when a task starts**, not up front. Empty placeholder folders add noise and no value.
3. **Python with uv.** The root `pyproject.toml` holds only the dev tools (pytest, ruff, mypy) and their config.
4. **Each task becomes a uv workspace member** (added in task 1.1): its own small `pyproject.toml` with a uniquely
   named package, e.g. `agentic_loops`. This avoids import collisions between tasks and lets each task declare only
   the dependencies it really uses.
5. **Mermaid diagrams inside markdown**, rendered natively by GitHub.
6. **Progress lives in `PROGRESS.md`**, which `CLAUDE.md` `@import`s so every session starts with the current state.
7. **CI (GitHub Actions: ruff, mypy, pytest) is added with the first tested code (task 1.1)**, not before.

## Consequences

- A small amount of repetition (one `pyproject.toml` per task) in exchange for isolation and clear dependencies.
- The root `uv sync` installs every task, so `uv run pytest` at the root tests everything.
- Adding a task means: copy the template, add a `pyproject.toml`, register it as a workspace member.
