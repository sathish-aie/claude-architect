# Progress

**Legend:** ⬜ not started · 🟡 in progress · ✅ done (Definition of Done met)

## Current focus

Project foundation complete. No certification task started yet.

## Next step

Start **Task 1.1: Design and implement agentic loops** (Phase 1). Begin with the concept lesson, then add
`anthropic` as a dependency, set up the uv workspace member and add CI (see ADR 0001).

## Phase 1: Agentic Architecture & Orchestration (27%)

| ID | Task | Status | Link |
|----|------|--------|------|
| 1.1 | Design and implement agentic loops | ⬜ | |
| 1.2 | Orchestrate coordinator–subagent systems | ⬜ | |
| 1.3 | Configure subagent invocation and context passing | ⬜ | |
| 1.4 | Build multi-step workflows with enforcement and handoff | ⬜ | |
| 1.5 | Use Agent SDK hooks to intercept and normalize | ⬜ | |
| 1.6 | Choose task decomposition strategies | ⬜ | |
| 1.7 | Manage sessions: resume and fork | ⬜ | |

## Phase 2: Tool Design & MCP Integration (18%)

| ID | Task | Status | Link |
|----|------|--------|------|
| 2.1 | Design clear tool interfaces | ⬜ | |
| 2.2 | Return structured errors from MCP tools | ⬜ | |
| 2.3 | Distribute tools across agents; set tool_choice | ⬜ | |
| 2.4 | Integrate MCP servers into Claude Code and agents | ⬜ | |
| 2.5 | Use the built-in tools well | ⬜ | |

## Phase 3: Claude Code Configuration & Workflows (20%)

| ID | Task | Status | Link |
|----|------|--------|------|
| 3.1 | Organize CLAUDE.md files | ⬜ | |
| 3.2 | Create slash commands and skills | ⬜ | |
| 3.3 | Apply path-specific rules | ⬜ | |
| 3.4 | Choose plan mode or direct execution | ⬜ | |
| 3.5 | Refine iteratively | ⬜ | |
| 3.6 | Run Claude Code in CI/CD | ⬜ | |

## Phase 4: Prompt Engineering & Structured Output (20%)

| ID | Task | Status | Link |
|----|------|--------|------|
| 4.1 | Write explicit criteria to cut false positives | ⬜ | |
| 4.2 | Use few-shot examples | ⬜ | |
| 4.3 | Enforce structured output with tools and JSON Schema | ⬜ | |
| 4.4 | Validate, retry and learn | ⬜ | |
| 4.5 | Plan batch processing | ⬜ | |
| 4.6 | Design multi-pass and multi-instance review | ⬜ | |

## Phase 5: Context Management & Reliability (15%)

| ID | Task | Status | Link |
|----|------|--------|------|
| 5.1 | Keep critical facts in long conversations | ⬜ | |
| 5.2 | Escalate at the right moments | ⬜ | |
| 5.3 | Propagate errors across agents | ⬜ | |
| 5.4 | Manage context in large codebases | ⬜ | |
| 5.5 | Design human review and calibrate confidence | ⬜ | |
| 5.6 | Keep provenance in multi-source synthesis | ⬜ | |

## Labs (exam-guide exercises)

| ID | Lab | Combines | Status | Link |
|----|-----|----------|--------|------|
| Ex1 | Multi-tool support agent with escalation | 1.1, 1.4, 1.5, 2.1, 2.2, 5.2 | ⬜ | |
| Ex2 | Team Claude Code configuration | 2.4, 3.1–3.3 | ⬜ | |
| Ex3 | Structured extraction pipeline | 4.3–4.5, 5.5 | ⬜ | |
| Ex4 | Multi-agent research coordinator | 1.2, 1.3, 5.3, 5.6 | ⬜ | |

## Session log

One line per session, newest first: `YYYY-MM-DD: what was done → what's next`.

- 2026-12-07: Project foundation: repo structure, CLAUDE.md, roadmap, standards, ADR 0001, GitHub repo → start Task 1.1.
