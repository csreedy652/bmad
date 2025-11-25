# BMM Implementation Workflows (Phase 4)

**Reading Time:** ~12 minutes

## Overview

Phase 4 (Implementation) workflows manage the iterative sprint-based development cycle using a **story-centric workflow** where each story moves through a defined lifecycle from creation to completion.

**Key principle:** One story at a time, move it through the entire lifecycle before starting the next.

**Two Workflow Options:** BMM now supports two implementation approaches:
1. **Traditional Flow:** `develop-story` → `code-review` → `story-done`
2. **MLE-Agent Flow:** `advisor` → `task-planner` → `coder` ↔ `debugger` → `reporter` → `story-done`

---

## Complete Workflow Context

Phase 4 is the final phase of the BMad Method workflow. To see how implementation fits into the complete methodology:

![BMad Method Workflow - Standard Greenfield](./images/workflow-method-greenfield.svg)

_Complete workflow showing Phases 1-4. Phase 4 (Implementation) is the rightmost column, showing the iterative epic and story cycles detailed below._

---

## Phase 4 Workflow Lifecycle

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','fontSize':'16px','fontFamily':'arial'}}}%%
graph TB
    subgraph Setup["<b>SPRINT SETUP - Run Once</b>"]
        direction TB
        SprintPlanning["<b>SM: sprint-planning</b><br/>Initialize sprint status file"]
    end

    subgraph EpicCycle["<b>EPIC CYCLE - Repeat Per Epic</b>"]
        direction TB
        EpicContext["<b>SM: epic-tech-context</b><br/>Generate epic technical guidance"]
        ValidateEpic["<b>SM: validate-epic-tech-context</b><br/>(Optional validation)"]

        EpicContext -.->|Optional| ValidateEpic
        ValidateEpic -.-> StoryLoopStart
        EpicContext --> StoryLoopStart[Start Story Loop]
    end

    subgraph StoryLoop["<b>STORY LIFECYCLE - Repeat Per Story</b>"]
        direction TB

        CreateStory["<b>SM: create-story</b><br/>Create next story from queue"]
        ValidateStory["<b>SM: validate-create-story</b><br/>(Optional validation)"]
        StoryContext["<b>SM: story-context</b><br/>Assemble dynamic context"]
        StoryReady["<b>SM: story-ready-for-dev</b><br/>Mark ready without context"]
        ValidateContext["<b>SM: validate-story-context</b><br/>(Optional validation)"]
        DevStory["<b>DEV: develop-story</b><br/>Implement with tests"]
        CodeReview["<b>DEV: code-review</b><br/>Senior dev review"]
        StoryDone["<b>DEV: story-done</b><br/>Mark complete, advance queue"]

        CreateStory -.->|Optional| ValidateStory
        ValidateStory -.-> StoryContext
        CreateStory --> StoryContext
        CreateStory -.->|Alternative| StoryReady
        StoryContext -.->|Optional| ValidateContext
        ValidateContext -.-> DevStory
        StoryContext --> DevStory
        StoryReady -.-> DevStory
        DevStory --> CodeReview
        CodeReview -.->|Needs fixes| DevStory
        CodeReview --> StoryDone
        StoryDone -.->|Next story| CreateStory
    end

    subgraph EpicClose["<b>EPIC COMPLETION</b>"]
        direction TB
        Retrospective["<b>SM: epic-retrospective</b><br/>Post-epic lessons learned"]
    end

    subgraph Support["<b>SUPPORTING WORKFLOWS</b>"]
        direction TB
        CorrectCourse["<b>SM: correct-course</b><br/>Handle mid-sprint changes"]
        WorkflowStatus["<b>Any Agent: workflow-status</b><br/>Check what's next"]
    end

    Setup --> EpicCycle
    EpicCycle --> StoryLoop
    StoryLoop --> EpicClose
    EpicClose -.->|Next epic| EpicCycle
    StoryLoop -.->|If issues arise| CorrectCourse
    StoryLoop -.->|Anytime| WorkflowStatus
    EpicCycle -.->|Anytime| WorkflowStatus

    style Setup fill:#e3f2fd,stroke:#1565c0,stroke-width:3px,color:#000
    style EpicCycle fill:#c5e1a5,stroke:#33691e,stroke-width:3px,color:#000
    style StoryLoop fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style EpicClose fill:#ffcc80,stroke:#e65100,stroke-width:3px,color:#000
    style Support fill:#fff3e0,stroke:#e65100,stroke-width:3px,color:#000

    style SprintPlanning fill:#90caf9,stroke:#0d47a1,stroke-width:2px,color:#000
    style EpicContext fill:#aed581,stroke:#1b5e20,stroke-width:2px,color:#000
    style ValidateEpic fill:#c5e1a5,stroke:#33691e,stroke-width:1px,color:#000
    style CreateStory fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style ValidateStory fill:#e1bee7,stroke:#6a1b9a,stroke-width:1px,color:#000
    style StoryContext fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style StoryReady fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style ValidateContext fill:#e1bee7,stroke:#6a1b9a,stroke-width:1px,color:#000
    style DevStory fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px,color:#000
    style CodeReview fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px,color:#000
    style StoryDone fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px,color:#000
    style Retrospective fill:#ffb74d,stroke:#e65100,stroke-width:2px,color:#000
```

---

## Quick Reference

| Workflow                       | Agent | When                             | Purpose                                     |
| ------------------------------ | ----- | -------------------------------- | ------------------------------------------- |
| **sprint-planning**            | SM    | Once at Phase 4 start            | Initialize sprint tracking file             |
| **epic-tech-context**          | SM    | Per epic                         | Generate epic-specific technical guidance   |
| **validate-epic-tech-context** | SM    | Optional after epic-tech-context | Validate tech spec against checklist        |
| **create-story**               | SM    | Per story                        | Create next story from epic backlog         |
| **validate-create-story**      | SM    | Optional after create-story      | Independent validation of story draft       |
| **story-context**              | SM    | Optional per story               | Assemble dynamic story context XML          |
| **validate-story-context**     | SM    | Optional after story-context     | Validate story context against checklist    |
| **story-ready-for-dev**        | SM    | Optional per story               | Mark story ready without generating context |
| **develop-story**              | DEV   | Per story                        | Implement story with tests                  |
| **code-review**                | DEV   | Per story                        | Senior dev quality review                   |
| **story-done**                 | DEV   | Per story                        | Mark complete and advance queue             |
| **epic-retrospective**         | SM    | After epic complete              | Review lessons and extract insights         |
| **correct-course**             | SM    | When issues arise                | Handle significant mid-sprint changes       |
| **workflow-status**            | Any   | Anytime                          | Check "what should I do now?"               |

### MLE-Agent Workflow (Alternative)

| Workflow          | Agent | When                           | Purpose                                       |
| ----------------- | ----- | ------------------------------ | --------------------------------------------- |
| **advisor**       | DEV   | Per story (after story-ready)  | Analyze story + codebase, generate suggestions |
| **task-planner**  | DEV   | After advisor (human reviewed) | Break suggestions into granular tasks         |
| **coder**         | DEV   | After planner (human reviewed) | Implement tasks with auto-debugger loop       |
| **debugger**      | DEV   | Auto or manual per task        | Validate via tests, linting, sandbox          |
| **reporter**      | DEV   | After all tasks complete       | Generate implementation summary               |

---

## Agent Roles

### SM (Scrum Master) - Primary Implementation Orchestrator

**Workflows:** sprint-planning, epic-tech-context, validate-epic-tech-context, create-story, validate-create-story, story-context, validate-story-context, story-ready-for-dev, epic-retrospective, correct-course

**Responsibilities:**

- Initialize and maintain sprint tracking
- Generate technical context (epic and story level)
- Orchestrate story lifecycle with optional validations
- Mark stories ready for development
- Handle course corrections
- Facilitate retrospectives

### DEV (Developer) - Implementation and Quality

**Traditional Workflows:** develop-story, code-review, story-done

**MLE-Agent Workflows:** advisor, task-planner, coder, debugger, reporter, story-done

**Responsibilities:**

- Implement stories with tests
- Perform senior developer code reviews
- Mark stories complete and advance queue
- Ensure quality and adherence to standards
- (MLE) Analyze requirements and generate implementation suggestions
- (MLE) Break down tasks and validate implementation in sandbox

---

## Story Lifecycle States

Stories move through these states in the sprint status file:

1. **TODO** - Story identified but not started
2. **IN PROGRESS** - Story being implemented (create-story → story-context → dev-story)
3. **READY FOR REVIEW** - Implementation complete, awaiting code review
4. **DONE** - Accepted and complete

---

## Typical Sprint Flow

### Sprint 0 (Planning Phase)

- Complete Phases 1-3 (Analysis, Planning, Solutioning)
- PRD/GDD + Architecture complete
- **V6: Epics+Stories created via create-epics-and-stories workflow (runs AFTER architecture)**

### Sprint 1+ (Implementation Phase)

**Start of Phase 4:**

1. SM runs `sprint-planning` (once)

**Per Epic:**

1. SM runs `epic-tech-context`
2. SM optionally runs `validate-epic-tech-context`

**Per Story (repeat until epic complete):**

1. SM runs `create-story`
2. SM optionally runs `validate-create-story`
3. SM runs `story-context` OR `story-ready-for-dev` (choose one)
4. SM optionally runs `validate-story-context` (if story-context was used)
5. DEV runs `develop-story`
6. DEV runs `code-review`
7. If code review passes: DEV runs `story-done`
8. If code review finds issues: DEV fixes in `develop-story`, then back to code-review

**After Epic Complete:**

- SM runs `epic-retrospective`
- Move to next epic (start with `epic-tech-context` again)

**As Needed:**

- Run `workflow-status` anytime to check progress
- Run `correct-course` if significant changes needed

---

## MLE-Agent Workflow (Alternative Implementation Flow)

The MLE-Agent workflow provides a more structured approach to story implementation, inspired by machine learning engineering agent patterns. It breaks the implementation process into specialized phases with explicit human review checkpoints.

### MLE-Agent Flow Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','fontSize':'16px','fontFamily':'arial'}}}%%
graph TB
    subgraph MLE["<b>MLE-AGENT STORY IMPLEMENTATION</b>"]
        direction TB

        StoryReady["Story Ready for Dev"]

        subgraph Analysis["<b>ANALYSIS PHASE</b>"]
            Advisor["<b>DEV: advisor</b><br/>Analyze story + RAG codebase<br/>Generate suggestions"]
            HumanReview1["<b>HUMAN REVIEW 1</b><br/>Review suggestions<br/>Approve approach"]
        end

        subgraph Planning["<b>PLANNING PHASE</b>"]
            Planner["<b>DEV: task-planner</b><br/>Break into granular tasks"]
            HumanReview2["<b>HUMAN REVIEW 2</b><br/>Review task breakdown<br/>Approve tasks"]
        end

        subgraph Implementation["<b>IMPLEMENTATION PHASE</b>"]
            Coder["<b>DEV: coder</b><br/>Implement tasks"]
            Debugger["<b>DEV: debugger</b><br/>Validate in sandbox"]
        end

        subgraph Completion["<b>COMPLETION PHASE</b>"]
            Reporter["<b>DEV: reporter</b><br/>Generate summary"]
            StoryDone["<b>DEV: story-done</b><br/>Mark complete"]
        end

        StoryReady --> Advisor
        Advisor --> HumanReview1
        HumanReview1 --> Planner
        Planner --> HumanReview2
        HumanReview2 --> Coder
        Coder --> Debugger
        Debugger -->|Pass| Coder
        Debugger -->|Fail| Coder
        Coder -->|All tasks done| Reporter
        Reporter --> StoryDone
    end

    style Analysis fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    style Planning fill:#c5e1a5,stroke:#33691e,stroke-width:2px,color:#000
    style Implementation fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#000
    style Completion fill:#ffcc80,stroke:#e65100,stroke-width:2px,color:#000
    style HumanReview1 fill:#ffcdd2,stroke:#c62828,stroke-width:2px,color:#000
    style HumanReview2 fill:#ffcdd2,stroke:#c62828,stroke-width:2px,color:#000
```

### When to Use MLE-Agent Workflow

Choose MLE-Agent workflow when:
- Story is complex with multiple possible implementation approaches
- You want explicit human review of suggestions before coding
- Project benefits from detailed task breakdown
- Sandbox validation/debugging is important
- You want comprehensive implementation documentation

Choose Traditional workflow when:
- Story is straightforward with clear implementation path
- Quick turnaround is prioritized
- Team is familiar with codebase patterns
- Story has well-defined tasks already

### MLE-Agent Workflow Components

#### 1. Advisor
**Purpose:** Analyze story requirements against codebase to generate implementation suggestions.

**Features:**
- Optional RAG integration for codebase search
- Data preview functions for understanding existing patterns
- Confidence-rated suggestions with alternatives
- Risk assessment and dependency identification

**Output:** `{story_key}.advisor-suggestions.md`

**Human Review Required:** Yes - approve approach before proceeding

#### 2. Task Planner
**Purpose:** Transform approved suggestions into granular, executable task breakdown.

**Features:**
- Hierarchical task structure (Tasks → Subtasks)
- Dependency ordering
- Complexity estimation
- Test task generation

**Output:** `{story_key}.task-breakdown.md` + Updates story Tasks/Subtasks section

**Human Review Required:** Yes - approve task breakdown before coding

#### 3. Coder
**Purpose:** Execute task breakdown by implementing code changes.

**Features:**
- Task-by-task implementation
- Automatic debugger invocation after each task
- File boundary enforcement
- Progress tracking in story file

**Loops with:** Debugger (for validation)

#### 4. Debugger
**Purpose:** Validate implementation through execution and testing.

**Features:**
- Static analysis (linting, type checking)
- Test execution with focused scope
- Sandbox code execution
- Similar issue search for fix suggestions

**Output:** `{story_key}.debug-report.md`

**Returns:** PASS / FAIL / PARTIAL to Coder

#### 5. Reporter
**Purpose:** Generate comprehensive implementation summary.

**Features:**
- Executive summary for stakeholders
- Technical details for developers
- Test coverage metrics
- Changelog entry generation

**Output:** `{story_key}.implementation-summary.md` + `{story_key}.changelog.md`

### MLE-Agent Sprint Flow

**Per Story (MLE-Agent approach):**

1. SM runs `create-story` (same as traditional)
2. SM runs `story-ready-for-dev` (mark story ready)
3. DEV runs `advisor` → generates suggestions
4. **HUMAN REVIEW:** Approve suggestions, resolve decisions
5. DEV runs `task-planner` → generates task breakdown
6. **HUMAN REVIEW:** Approve task breakdown
7. DEV runs `coder` → implements (auto-loops with debugger)
8. DEV runs `reporter` → generates summary
9. DEV runs `story-done` → marks complete

---

## Key Principles

### One Story at a Time

Complete each story's full lifecycle before starting the next. This prevents context switching and ensures quality.

### Epic-Level Technical Context

Generate detailed technical guidance per epic (not per story) using `epic-tech-context`. This provides just-in-time architecture without upfront over-planning.

### Story Context (Optional)

Use `story-context` to assemble focused context XML for each story, pulling from PRD, architecture, epic context, and codebase docs. Alternatively, use `story-ready-for-dev` to mark a story ready without generating context XML.

### Quality Gates

Every story goes through `code-review` before being marked done. No exceptions.

### Continuous Tracking

The `sprint-status.yaml` file is the single source of truth for all implementation progress.

---

## Common Patterns

### Level 0-1 (Quick Flow)

```
tech-spec (PM)
  → sprint-planning (SM)
  → story loop (SM/DEV)
```

### Level 2-4 (BMad Method / Enterprise)

```
PRD (PM) → Architecture (Architect)
  → create-epics-and-stories (PM)  ← V6: After architecture!
  → implementation-readiness (Architect)
  → sprint-planning (SM, once)
  → [Per Epic]:
      epic-tech-context (SM)
      → story loop (SM/DEV)
      → epic-retrospective (SM)
  → [Next Epic]
```

---

## Related Documentation

- [Phase 2: Planning Workflows](./workflows-planning.md)
- [Phase 3: Solutioning Workflows](./workflows-solutioning.md)
- [Quick Spec Flow](./quick-spec-flow.md) - Level 0-1 fast track
- [Scale Adaptive System](./scale-adaptive-system.md) - Understanding project levels

---

## Troubleshooting

**Q: Which workflow should I run next?**
A: Run `workflow-status` - it reads the sprint status file and tells you exactly what to do.

**Q: Story needs significant changes mid-implementation?**
A: Run `correct-course` to analyze impact and route appropriately.

**Q: Do I run epic-tech-context for every story?**
A: No! Run once per epic, not per story. Use `story-context` or `story-ready-for-dev` per story instead.

**Q: Do I have to use story-context for every story?**
A: No, it's optional. You can use `story-ready-for-dev` to mark a story ready without generating context XML.

**Q: Can I work on multiple stories in parallel?**
A: Not recommended. Complete one story's full lifecycle before starting the next. Prevents context switching and ensures quality.

**Q: What if code review finds issues?**
A: DEV runs `develop-story` to make fixes, re-runs tests, then runs `code-review` again until it passes.

**Q: When do I run validations?**
A: Validations are optional quality gates. Use them when you want independent review of epic tech specs, story drafts, or story context before proceeding.

**Q: How do I switch between Traditional and MLE-Agent workflow?**
A: Both workflows are available on the DEV agent menu. Choose based on story complexity. You can use different workflows for different stories.

**Q: Do I need to run advisor for every story?**
A: Only if using MLE-Agent workflow. For Traditional workflow, use `develop-story` directly.

**Q: What if debugger keeps failing?**
A: After 3 consecutive failures, debugger suggests stopping for manual investigation. Check the debug report for root cause analysis.

**Q: Can I skip human review checkpoints in MLE workflow?**
A: Not recommended. Human reviews after advisor and planner are designed to catch issues early. You can pre-approve by editing the output files.

**Q: How do I enable/disable RAG in advisor?**
A: Set `enable_rag: true/false` in the advisor workflow.yaml or specify in project config.

---

_Phase 4 Implementation - One story at a time, done right._
