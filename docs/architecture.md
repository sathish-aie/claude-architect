# Repository architecture

How the parts of this repo fit together, and how a task moves from "not started" to "done".

```mermaid
flowchart LR
    subgraph Guide["Guidance (always loaded by Claude Code)"]
        CM[CLAUDE.md<br/>mentor workflow + DoD]
        PR[PROGRESS.md<br/>status + next step]
        ST[docs/standards.md]
    end
    subgraph Plan["Planning"]
        RM[docs/roadmap.md<br/>30 tasks + 4 labs]
        ADR[docs/decisions/<br/>ADRs]
        TPL[docs/templates/<br/>task-README.md]
    end
    subgraph Work["Implementations"]
        PH[phases/0N-domain/id-slug/<br/>code + tests + README]
        LB[labs/exN-slug/<br/>capstone exercises]
    end
    CM --> PR
    CM --> ST
    RM -->|defines| PH
    TPL -->|copied into| PH
    PH -->|combined in| LB
    PH -->|decisions| ADR
    PH -->|status| PR
    LB -->|status| PR
```

## Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Learning: teach concept + check questions
    Learning --> Designing: user proposes, Claude challenges
    Designing --> Building: create task branch
    Building --> Validating: tests + README + diagram
    Validating --> Building: DoD item missing
    Validating --> Done: all DoD checks pass, PR merged
    Done --> [*]
```
