# Claude Certified Architect: hands-on prep

Production-oriented implementations of every task statement in the **Claude Certified Architect – Foundations
(CCAR-F)** exam guide. Each task is a small, tested, documented project built on the Claude API, the Claude Agent SDK,
Claude Code and MCP.

## Progress

| Phase | Domain | Weight | Done |
|-------|--------|--------|------|
| 1 | [Agentic Architecture & Orchestration](phases/01-agentic-architecture/) | 27% | 0 / 7 |
| 2 | [Tool Design & MCP Integration](phases/02-tool-design-mcp/) | 18% | 0 / 5 |
| 3 | [Claude Code Configuration & Workflows](phases/03-claude-code-config/) | 20% | 0 / 6 |
| 4 | [Prompt Engineering & Structured Output](phases/04-prompting-structured-output/) | 20% | 0 / 6 |
| 5 | [Context Management & Reliability](phases/05-context-reliability/) | 15% | 0 / 6 |
| – | [Labs](labs/) (exam-guide exercises) | – | 0 / 4 |

Task-by-task status: [PROGRESS.md](PROGRESS.md) · Full plan: [docs/roadmap.md](docs/roadmap.md)

## What every task delivers

- **Code:** typed Python, linted and type-checked
- **Tests:** mocked unit tests (fast and free), plus an opt-in live API test
- **README:** the concept in plain English, production use, design trade-offs and exam takeaways
- **Diagram:** a Mermaid architecture or sequence diagram that matches the code

Standards: [docs/standards.md](docs/standards.md) · Decisions: [docs/decisions/](docs/decisions/) · Repo map: [docs/architecture.md](docs/architecture.md)

## Repository layout

```
phases/0N-<domain>/<id>-<slug>/   one folder per exam task statement
labs/exN-<slug>/                  four capstone exercises from the exam guide
docs/                             roadmap, standards, architecture, ADRs, templates
CLAUDE.md                         working agreement for Claude Code sessions
PROGRESS.md                       status of every task
```

## Getting started

```bash
# needs Python 3.12+ and uv
uv sync
cp .env.example .env      # add ANTHROPIC_API_KEY (only needed for live tests)
uv run pytest             # unit tests; live API tests are skipped by default
uv run pytest -m live     # opt-in live tests
```

## License

[MIT](LICENSE)
