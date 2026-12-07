# Roadmap: Claude Certified Architect – Foundations (CCAR-F)

**Exam:** 60 questions in 4 realistic production scenarios · 120 min · pass mark 720/1000 · valid 12 months.
**Exam guide:** v1.0, effective July 2026. It is open only to employees of Claude Partner Network companies; check eligibility before paying.

Each task below lists **what the exam tests**, **what we build**, and **the anti-patterns to prove we avoid**.
The standard deliverables for *every* task are code, tests, a README with a Mermaid diagram, and a PROGRESS.md update
(see the Definition of Done in [CLAUDE.md](../CLAUDE.md)).

## Milestones

| Milestone | Scope | Exit criteria |
|-----------|-------|---------------|
| M0 Foundation | Repo, CLAUDE.md, standards, roadmap | ✅ done |
| M1 Agentic core | 1.1–1.7 + Lab Ex1 | Own agentic loop, subagents, hooks, sessions; Ex1 support agent works end to end |
| M2 Tools & MCP | 2.1–2.5 | A custom MCP server with structured errors, plugged into Claude Code and an agent |
| M3 Claude Code | 3.1–3.6 + Lab Ex2 | Team-ready `.claude/` config; Claude Code runs headless in CI |
| M4 Prompting & output | 4.1–4.6 + Lab Ex3 | Extraction pipeline with schema validation, retries and batch processing |
| M5 Reliability | 5.1–5.6 + Lab Ex4 | Research coordinator with error propagation, provenance and human review |
| M6 Exam ready | Sample questions, scenario drill | Can explain all 30 task statements out loud |

Suggested pace (5 weeks): **W1** Claude API, the agentic loop and tools (1.1, 2.1–2.3, Ex1) · **W2** Agent SDK and multi-agent
(1.2–1.7, 2.5, Ex4) · **W3** Claude Code and MCP (2.4, 3.1–3.6, Ex2) · **W4** Prompting and reliability (4.x, 5.x, Ex3) · **W5** Exam readiness.

---

## Phase 1: Agentic Architecture & Orchestration (27%)

### 1.1 Design and implement agentic loops
- **Exam tests:** loop = send request → check `stop_reason` → run tools on `"tool_use"` → append `tool_result` → repeat; stop on `"end_turn"`. Model-driven decisions vs fixed decision trees.
- **Build:** a minimal agentic loop on the Messages API with 2–3 real tools, written from scratch without a framework.
- **Anti-patterns to prove avoided:** parsing text to decide when to stop; an iteration cap as the *main* stop condition (a safety cap is fine); treating any assistant text as "done".

### 1.2 Orchestrate coordinator–subagent systems
- **Exam tests:** hub-and-spoke, where the coordinator routes all communication, errors and info. Subagents have isolated context. The coordinator decomposes, delegates, aggregates and iterates when synthesis shows gaps.
- **Build:** a coordinator that splits a broad question across subagents with non-overlapping scopes and re-delegates when gaps appear.
- **Anti-patterns:** subagents talking to each other directly; decomposition so narrow that parts of the topic are missed; duplicated work.

### 1.3 Configure subagent invocation and context passing
- **Exam tests:** the Task tool spawns subagents, and `allowedTools` must include `"Task"`. `AgentDefinition` (description, system prompt, tool restrictions). Parallel subagents come from several Task calls in one response. Context is passed explicitly.
- **Build:** Agent SDK subagents with `AgentDefinition`s, run in parallel, with source metadata (URL, page) kept separate from content.
- **Anti-patterns:** assuming subagents inherit the coordinator's history; step-by-step scripts instead of goals plus quality criteria.

### 1.4 Build multi-step workflows with enforcement and handoff
- **Exam tests:** programmatic gates (hooks, prerequisites) vs prompt guidance. Use code where compliance must be guaranteed. Split multi-issue requests. Structured handoff to humans.
- **Build:** block `process_refund` until `get_customer` has returned a verified ID, plus a structured human-handoff payload (customer ID, root cause, amount, recommended action).
- **Anti-patterns:** "please always verify first" written only in the prompt.

### 1.5 Use Agent SDK hooks to intercept and normalize
- **Exam tests:** `PostToolUse` hooks normalize mixed formats (Unix time, ISO 8601, status codes). Pre-tool hooks block policy breaks (e.g. refunds over $500) and redirect them to human escalation. Hooks are deterministic; prompts are probabilistic.
- **Build:** a pre-tool policy hook and a post-tool normalization hook, each with tests.
- **Anti-patterns:** relying on the model to normalize formats or to respect hard limits.

### 1.6 Choose task decomposition strategies
- **Exam tests:** prompt chaining for predictable multi-step work vs dynamic decomposition for open-ended investigation. Per-file passes plus a cross-file integration pass.
- **Build:** the same code-review job done both ways, with a comparison of the results in the README.
- **Anti-patterns:** one giant prompt for a multi-file review; a fixed chain for an open-ended investigation.

### 1.7 Manage sessions: resume and fork
- **Exam tests:** `--resume <session-name>`; `fork_session` to compare approaches from a shared baseline; tell a resumed session which files changed; start fresh with a structured summary when old tool results are stale.
- **Build:** a demo script that resumes, forks and does a fresh start with a summary, with a decision guide in the README.
- **Anti-patterns:** resuming a session whose tool results are stale without telling it what changed.

## Phase 2: Tool Design & MCP Integration (18%)

### 2.1 Design clear tool interfaces
- **Exam tests:** descriptions drive tool selection. Include input formats, examples, edge cases and boundaries. Fix overlapping tools by renaming or splitting them. Watch for system-prompt keywords that override good descriptions.
- **Build:** split an overlapping `analyze_document` into `extract_data_points` / `summarize_content` / `verify_claim_against_source`, and measure routing accuracy before and after on a fixed prompt set.

### 2.2 Return structured errors from MCP tools
- **Exam tests:** the `isError` flag; error kinds (transient, validation, business rule, permission); `errorCategory`, `isRetryable` and a readable message; recover locally vs escalate; an access failure is not the same as an empty result.
- **Build:** an MCP server whose tools return categorized errors, plus a client that retries transient errors and escalates the rest.

### 2.3 Distribute tools across agents; set tool_choice
- **Exam tests:** too many tools lowers selection accuracy (18 vs 4–5). Use role-scoped tool sets plus narrow cross-role helpers. Prefer constrained tools over generic ones. `tool_choice`: `auto` / `any` / forced.
- **Build:** cut an 18-tool agent down to role-scoped agents, and demo each `tool_choice` mode.

### 2.4 Integrate MCP servers into Claude Code and agents
- **Exam tests:** `.mcp.json` (project, shared) vs `~/.claude.json` (user, personal); `${ENV}` expansion; resources to expose catalogs; community servers vs custom ones.
- **Build:** the 2.2 server configured in `.mcp.json` with env expansion, plus one exposed resource (a catalog).

### 2.5 Use the built-in tools well
- **Exam tests:** Grep (contents) vs Glob (paths); Read/Write vs Edit (Edit needs unique anchor text); build understanding incrementally.
- **Build:** an Agent SDK codebase explorer limited to Read/Grep/Glob, with a README on when to use each tool.

## Phase 3: Claude Code Configuration & Workflows (20%)

### 3.1 Organize CLAUDE.md files
- **Exam tests:** the user / project / subdirectory hierarchy; `@import`; `.claude/rules/` topic files; `/memory`.
- **Build:** refactor *this repo's* CLAUDE.md setup (already uses `@import`) and add a subdirectory CLAUDE.md where it earns its place.

### 3.2 Create slash commands and skills
- **Exam tests:** `.claude/commands/` vs `~/.claude/commands/`; skills with SKILL.md frontmatter; `context: fork`; `allowed-tools`; `argument-hint`; skills load on demand while CLAUDE.md is always loaded.
- **Build:** a `/task-status` command and a forked `dod-check` skill for this repo.

### 3.3 Apply path-specific rules
- **Exam tests:** rule files with YAML `paths:` globs that load only when matching files are edited.
- **Build:** `.claude/rules/tests.md` (paths `**/tests/**`) and `.claude/rules/python.md` for this repo.

### 3.4 Choose plan mode or direct execution
- **Exam tests:** plan mode for multi-file, architectural or multi-option work; direct execution for small, clear changes; an Explore subagent keeps discovery out of the main context.
- **Build:** a written experiment with three tasks (one-file fix, multi-file migration, new feature) and the observations.

### 3.5 Refine iteratively
- **Exam tests:** 2–3 concrete input/output examples beat long prose; tests first; the interview pattern; batch interacting issues together.
- **Build:** a documented before/after refinement of a real prompt, with the examples and the results.

### 3.6 Run Claude Code in CI/CD
- **Exam tests:** `-p`; `--output-format json` with `--json-schema`; CLAUDE.md carries review criteria into CI; an independent reviewer instance; avoid duplicate PR comments.
- **Build:** a GitHub Actions workflow that runs a headless Claude review on PRs and emits schema-validated JSON findings.

## Phase 4: Prompt Engineering & Structured Output (20%)

### 4.1 Write explicit criteria to cut false positives
- **Build:** turn a vague review prompt into explicit categories and severity levels, then count false positives before and after on a fixed sample.

### 4.2 Use few-shot examples
- **Build:** add 2–4 targeted examples (with reasoning and the exact output format) and measure the change on ambiguous cases.

### 4.3 Enforce structured output with tools and JSON Schema
- **Exam tests:** `tool_use` with a schema fixes syntax errors, not semantic ones; nullable optional fields; enums with `"other"` + detail and `"unclear"`.
- **Build:** an extraction tool schema plus Pydantic models.

### 4.4 Validate, retry and learn
- **Exam tests:** retry with the document, the failed output and the exact validation error; retries can't recover missing info; `detected_pattern`; check `calculated_total` against `stated_total`.
- **Build:** a validation-retry loop with a bounded number of retries and a conflict flag.

### 4.5 Plan batch processing
- **Exam tests:** Message Batches is 50% cheaper and finishes within 24 h with no latency SLA; no multi-turn tool calls inside a batch; `custom_id`; resubmit only failures.
- **Build:** batch-submit 100 documents, collect results by `custom_id`, and resubmit failures.

### 4.6 Design multi-pass and multi-instance review
- **Build:** self-review vs an independent reviewer instance, with per-file and cross-file passes and confidence-based routing.

## Phase 5: Context Management & Reliability (15%)

### 5.1 Keep critical facts in long conversations
- **Build:** a persistent "case facts" block plus trimming of tool output, with a test showing that key numbers survive a long conversation.

### 5.2 Escalate at the right moments
- **Exam tests:** escalate when the user explicitly asks, when policy is silent or has an exception, or when stuck. Sentiment and self-rated confidence are poor triggers. With several matching customers, ask for another identifier.
- **Build:** an escalation decider with few-shot examples and tests for each trigger.

### 5.3 Propagate errors across agents
- **Build:** subagent error reports (type, what was tried, partial results, alternatives) and coverage gaps marked in the synthesis.

### 5.4 Manage context in large codebases
- **Build:** a scratchpad file, an Explore subagent and a manifest for crash recovery, written up as a runbook.

### 5.5 Design human review and calibrate confidence
- **Build:** stratified sampling of high-confidence output, field-level confidence calibrated on labeled data, and routing of low-confidence items to people.

### 5.6 Keep provenance in multi-source synthesis
- **Build:** claim-to-source mappings preserved through summaries, conflicts shown with their sources, and dates required.

---

## Labs (exam-guide exercises)

| Lab | Folder | What it is | Builds on |
|-----|--------|-----------|-----------|
| Ex1 | `labs/ex1-support-agent/` | Multi-tool customer-support agent with escalation, a refund-limit hook and multi-issue requests | 1.1, 1.4, 1.5, 2.1, 2.2, 5.2 |
| Ex2 | `labs/ex2-team-claude-code/` | Configure Claude Code for a team: hierarchy, rules, forked skill, two MCP scopes | 2.4, 3.1–3.3 |
| Ex3 | `labs/ex3-extraction-pipeline/` | Extraction over varied documents, a 100-doc batch, confidence-based human review | 4.3–4.5, 5.5 |
| Ex4 | `labs/ex4-research-coordinator/` | Coordinator with search, analysis, synthesis and report subagents; one source fails on purpose | 1.2, 1.3, 5.3, 5.6 |

## Official resources

- Certification page and exam guide (PDF): Anthropic Partner Academy
- Free courses: *Building with the Claude API*, *Claude Code in Action*, *Introduction to MCP*, *MCP: Advanced Topics*,
  *Introduction to agent skills*, *Introduction to subagents*
- Docs: Messages API, tool use, Agent SDK (subagents, hooks, sessions), Claude Code (memory, skills, MCP, headless), Message Batches
