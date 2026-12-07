# Phase 1: Agentic Architecture & Orchestration

**Exam weight:** 27%

How an agent actually runs: the loop that calls tools until the model is done, how a coordinator splits work across subagents, and how code (hooks, gates) guarantees what prompts can only suggest.

Each task gets its own folder here, created from [the task template](../../docs/templates/task-README.md) when work starts.
What each task tests and what we build: [docs/roadmap.md](../../docs/roadmap.md). Status: [PROGRESS.md](../../PROGRESS.md).

| ID | Task | Folder |
|----|------|--------|
| 1.1 | Design and implement agentic loops | `1.1-<slug>/` (created when the task starts) |
| 1.2 | Orchestrate coordinator–subagent systems | `1.2-<slug>/` (created when the task starts) |
| 1.3 | Configure subagent invocation and context passing | `1.3-<slug>/` (created when the task starts) |
| 1.4 | Build multi-step workflows with enforcement and handoff | `1.4-<slug>/` (created when the task starts) |
| 1.5 | Use Agent SDK hooks to intercept and normalize | `1.5-<slug>/` (created when the task starts) |
| 1.6 | Choose task decomposition strategies | `1.6-<slug>/` (created when the task starts) |
| 1.7 | Manage sessions: resume and fork | `1.7-<slug>/` (created when the task starts) |
