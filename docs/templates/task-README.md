# <ID> <Task title>

> **Phase:** <N: domain name> · **Status:** 🟡 in progress · **Exam weight of phase:** <x%>

## Concept in plain English

<!-- 3–6 sentences plus an everyday analogy. What is it? Explain it to a smart friend who has never used Claude. -->

## Why it matters / where it's used in production

<!-- Which real problem does it solve? Give 2–3 concrete production examples (support bots, coding agents, pipelines...). What breaks without it? -->

## Architecture

```mermaid
%% Use a sequenceDiagram for loops/message flows, a flowchart for components/decisions. It must match the code.
sequenceDiagram
    participant U as User
    participant A as Agent
    U->>A: ...
```

## How it works

<!-- Walk through the code: the main files, the key functions and the control flow. Link to files. -->

| File | Responsibility |
|------|----------------|
| `src/<pkg>/...` | ... |

## Design decisions & trade-offs

<!-- What did we choose, what did we reject, and why? Link the ADR if one was written. -->

| Decision | Alternative | Why we chose this |
|----------|-------------|-------------------|
| ... | ... | ... |

## Run it

```bash
uv sync
uv run python -m <pkg>          # or the demo entry point
```

## Tests

```bash
uv run pytest phases/<domain>/<id>-<slug>
uv run pytest -m live phases/<domain>/<id>-<slug>   # opt-in, costs API credits
```

<!-- List what the tests prove: happy path, failure paths, anti-pattern avoided. -->

## Exam takeaways & anti-patterns

<!-- The 3–5 points the exam tests for this task, and the anti-patterns this code avoids. -->

- ...

## References

- <!-- Official docs / course sections used -->

## Definition of Done

- [ ] Code follows docs/standards.md
- [ ] `pytest`, `ruff check`, `mypy` pass
- [ ] Tests cover happy path, failures and the anti-pattern
- [ ] Every section above is filled in (no TODO / placeholders)
- [ ] Mermaid diagram matches the code
- [ ] ADR written if a significant decision was made
- [ ] PROGRESS.md updated
- [ ] Merged to `main` via PR
