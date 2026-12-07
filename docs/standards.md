# Engineering standards

These apply to every task and lab. The Definition of Done is in [CLAUDE.md](../CLAUDE.md#5-definition-of-done-a-task-is--only-when-all-are-true).

## Code

- Python 3.12+, managed with **uv**. Each task is a uv workspace member with its own small `pyproject.toml` and a
  uniquely named package, e.g. `agentic_loops` (see [ADR 0001](decisions/0001-repo-layout-and-tooling.md)).
- Type hints on every function signature. `mypy` must pass.
- `ruff` for lint and format. No warnings left behind.
- Small, readable modules. Prefer plain functions and dataclasses/Pydantic models over class hierarchies.
- No abstractions with a single implementation, no config for values that never change, no scaffolding "for later".
- Errors: never swallow exceptions. Distinguish *failure* from *valid empty result* (exam topic 2.2 / 5.3).
- Secrets come from environment variables only (`.env`, git-ignored). Never hard-code keys.
- Model IDs live in one constant per task, so they are easy to change.

## Testing

- **pytest**. Tests live in `<task>/tests/test_*.py`.
- Unit tests **mock the Anthropic client**, so they are fast, free and deterministic.
- Each task has at least:
  - a happy-path test,
  - failure-path tests (tool error, API error, bad input),
  - a test that shows the task's **exam anti-pattern** is avoided (e.g. the loop stops on `stop_reason`, not on text).
- Live tests calling the real API are marked `@pytest.mark.live` and skipped by default (`uv run pytest -m live`).
  They use a Haiku model and a small `max_tokens`.

## Documentation

- Every task folder has a `README.md` copied from [templates/task-README.md](templates/task-README.md), with every section filled in.
- Write for a reader who knows Python but not this concept. Use plain words and short sentences.
- Each task README ends with "Exam takeaways": the 3–5 points the exam will test.

## Architecture diagrams

- Use **Mermaid** in markdown. GitHub renders it natively: no image files, and diffs stay reviewable.
- Every task README has at least one diagram. Use a `sequenceDiagram` for loops and message flows and a
  `flowchart` for components or decisions.
- The diagram must match the code. Update both in the same commit.

## Decisions (ADRs)

- Record significant or debatable choices in `docs/decisions/NNNN-short-title.md` using
  Context / Decision / Consequences. Keep it under one page.
- If you'd have to explain the choice in a code review, it deserves an ADR.

## Git

- Branch per task: `task/<id>-<slug>`. Conventional Commits. PR then squash-merge to `main`.
- Never commit `.env`, API keys or large generated files.
