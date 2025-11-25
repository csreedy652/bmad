# MLE-Agent Workflow Architecture

**Reading Time:** ~10 minutes

## Overview

The MLE-Agent workflow is an alternative implementation approach for Phase 4 (Implementation) of the BMAD Method. It replaces the traditional `develop-story → code-review` flow with a more structured, multi-phase approach inspired by Machine Learning Engineering agent patterns.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           BMAD PHASE 4: IMPLEMENTATION                          │
│                                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                         STORY PREPARATION (SM Agent)                     │   │
│  │                                                                         │   │
│  │   create-story ──► story-context ──► story-ready-for-dev               │   │
│  │        │              (optional)            │                           │   │
│  │        └──────────────────────────────────►─┘                           │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      │                                          │
│                                      ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                    CHOOSE IMPLEMENTATION APPROACH                        │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                    │                                    │                       │
│                    ▼                                    ▼                       │
│  ┌──────────────────────────┐          ┌────────────────────────────────────┐  │
│  │   TRADITIONAL WORKFLOW   │          │      MLE-AGENT WORKFLOW            │  │
│  │      (DEV Agent)         │          │        (DEV Agent)                 │  │
│  │                          │          │                                    │  │
│  │  ┌──────────────────┐   │          │  ┌────────────────────────────┐   │  │
│  │  │  develop-story   │   │          │  │     ANALYSIS PHASE         │   │  │
│  │  │                  │   │          │  │  ┌──────────────────────┐  │   │  │
│  │  │ • Load story     │   │          │  │  │      ADVISOR         │  │   │  │
│  │  │ • Implement tasks│   │          │  │  │                      │  │   │  │
│  │  │ • Write tests    │   │          │  │  │ • Load story + RAG   │  │   │  │
│  │  │ • Validate       │   │          │  │  │ • Analyze codebase   │  │   │  │
│  │  └────────┬─────────┘   │          │  │  │ • Generate suggestions│  │   │  │
│  │           │             │          │  │  │ • Risk assessment    │  │   │  │
│  │           ▼             │          │  │  └──────────┬───────────┘  │   │  │
│  │  ┌──────────────────┐   │          │  │             │              │   │  │
│  │  │   code-review    │   │          │  │             ▼              │   │  │
│  │  │                  │   │          │  │  ┌──────────────────────┐  │   │  │
│  │  │ • Senior review  │   │          │  │  │   HUMAN REVIEW #1    │  │   │  │
│  │  │ • Best practices │   │          │  │  │  Approve suggestions │  │   │  │
│  │  │ • Quality check  │   │          │  │  └──────────┬───────────┘  │   │  │
│  │  └────────┬─────────┘   │          │  └─────────────┼──────────────┘   │  │
│  │           │             │          │                │                   │  │
│  │           │             │          │                ▼                   │  │
│  │           │             │          │  ┌────────────────────────────┐   │  │
│  │           │             │          │  │     PLANNING PHASE         │   │  │
│  │           │             │          │  │  ┌──────────────────────┐  │   │  │
│  │           │             │          │  │  │    TASK-PLANNER      │  │   │  │
│  │           │             │          │  │  │                      │  │   │  │
│  │           │             │          │  │  │ • Parse suggestions  │  │   │  │
│  │           │             │          │  │  │ • Create task tree   │  │   │  │
│  │           │             │          │  │  │ • Order dependencies │  │   │  │
│  │           │             │          │  │  │ • Estimate complexity│  │   │  │
│  │           │             │          │  │  └──────────┬───────────┘  │   │  │
│  │           │             │          │  │             │              │   │  │
│  │           │             │          │  │             ▼              │   │  │
│  │           │             │          │  │  ┌──────────────────────┐  │   │  │
│  │           │             │          │  │  │   HUMAN REVIEW #2    │  │   │  │
│  │           │             │          │  │  │  Approve task breakdown│ │   │  │
│  │           │             │          │  │  └──────────┬───────────┘  │   │  │
│  │           │             │          │  └─────────────┼──────────────┘   │  │
│  │           │             │          │                │                   │  │
│  │           │             │          │                ▼                   │  │
│  │           │             │          │  ┌────────────────────────────┐   │  │
│  │           │             │          │  │   IMPLEMENTATION PHASE     │   │  │
│  │           │             │          │  │                            │   │  │
│  │           │             │          │  │  ┌────────┐    ┌────────┐  │   │  │
│  │           │             │          │  │  │ CODER  │◄──►│DEBUGGER│  │   │  │
│  │           │             │          │  │  │        │    │        │  │   │  │
│  │           │             │          │  │  │• Impl  │    │• Tests │  │   │  │
│  │           │             │          │  │  │  tasks │    │• Lint  │  │   │  │
│  │           │             │          │  │  │• Track │    │• Sandbox│  │   │  │
│  │           │             │          │  │  │  files │    │• Search│  │   │  │
│  │           │             │          │  │  └────┬───┘    └────────┘  │   │  │
│  │           │             │          │  │       │                    │   │  │
│  │           │             │          │  └───────┼────────────────────┘   │  │
│  │           │             │          │          │                        │  │
│  │           │             │          │          ▼                        │  │
│  │           │             │          │  ┌────────────────────────────┐   │  │
│  │           │             │          │  │    COMPLETION PHASE        │   │  │
│  │           │             │          │  │  ┌──────────────────────┐  │   │  │
│  │           │             │          │  │  │      REPORTER        │  │   │  │
│  │           │             │          │  │  │                      │  │   │  │
│  │           │             │          │  │  │ • Generate summary   │  │   │  │
│  │           │             │          │  │  │ • Create changelog   │  │   │  │
│  │           │             │          │  │  │ • Document metrics   │  │   │  │
│  │           │             │          │  │  └──────────────────────┘  │   │  │
│  │           │             │          │  └────────────────────────────┘   │  │
│  │           │             │          │                                    │  │
│  └───────────┼─────────────┘          └──────────────────┬─────────────────┘  │
│              │                                           │                     │
│              └─────────────────────┬─────────────────────┘                     │
│                                    │                                           │
│                                    ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                         STORY COMPLETION (DEV Agent)                     │   │
│  │                                                                         │   │
│  │                              story-done                                 │   │
│  │                     Mark complete, advance queue                        │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Component Details

### 1. ADVISOR (Analysis Phase)

```
┌─────────────────────────────────────────────────────────────────┐
│                          ADVISOR                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUTS                          OUTPUTS                        │
│  ───────                         ────────                       │
│  • Story file (.md)              • advisor-suggestions.md       │
│  • Story context (.xml)          • Suggestions with confidence  │
│  • Architecture docs             • Risk assessment              │
│  • Tech spec                     • Decisions requiring review   │
│  • [Optional] Codebase RAG                                      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PROCESSING                            │   │
│  │                                                          │   │
│  │  1. Load story requirements                              │   │
│  │  2. Load project context (arch, tech-spec, UX)           │   │
│  │  3. [If RAG enabled] Search codebase for:                │   │
│  │     • Similar implementations                            │   │
│  │     • Reusable patterns                                  │   │
│  │     • Existing interfaces                                │   │
│  │  4. Analyze against acceptance criteria                  │   │
│  │  5. Generate implementation suggestions                  │   │
│  │  6. Rate confidence (HIGH/MEDIUM/LOW)                    │   │
│  │  7. Identify risks and blockers                          │   │
│  │  8. Flag decisions requiring human input                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CONFIGURATION                                                  │
│  ─────────────                                                  │
│  • enable_rag: true/false (toggle codebase search)             │
│  • data_preview_depth: summary | detailed | full               │
│  • search_scope: relevant | comprehensive | exhaustive         │
│                                                                 │
│  ════════════════════════════════════════════════════════════  │
│  ▼ HUMAN REVIEW CHECKPOINT                                     │
│    User must approve suggestions before proceeding              │
│  ════════════════════════════════════════════════════════════  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. TASK-PLANNER (Planning Phase)

```
┌─────────────────────────────────────────────────────────────────┐
│                       TASK-PLANNER                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUTS                          OUTPUTS                        │
│  ───────                         ────────                       │
│  • advisor-suggestions.md        • task-breakdown.md            │
│    (APPROVED)                    • Story file (Tasks section)   │
│  • Story file                    • Dependency graph             │
│  • Architecture docs             • Complexity estimates         │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PROCESSING                            │   │
│  │                                                          │   │
│  │  1. Verify suggestions are APPROVED                      │   │
│  │  2. Parse approved implementation approach               │   │
│  │  3. Map AC to implementation requirements                │   │
│  │  4. Create hierarchical task structure:                  │   │
│  │                                                          │   │
│  │     Task (T1) ─────────────────────────────────────     │   │
│  │       ├── Subtask (T1.1) ──► Atomic action              │   │
│  │       ├── Subtask (T1.2) ──► Atomic action              │   │
│  │       └── Subtask (T1.3) ──► Atomic action              │   │
│  │                                                          │   │
│  │  5. Order tasks by dependency                            │   │
│  │  6. Estimate complexity (S/M/L/XL)                       │   │
│  │  7. Generate test tasks (if enabled)                     │   │
│  │  8. Update story file Tasks/Subtasks section             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CONFIGURATION                                                  │
│  ─────────────                                                  │
│  • task_granularity: coarse | medium | fine                    │
│  • include_test_tasks: true/false                              │
│  • max_subtasks_per_task: 5 (default)                          │
│  • estimate_complexity: true/false                             │
│                                                                 │
│  ════════════════════════════════════════════════════════════  │
│  ▼ HUMAN REVIEW CHECKPOINT                                     │
│    User must approve task breakdown before coding               │
│  ════════════════════════════════════════════════════════════  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. CODER (Implementation Phase)

```
┌─────────────────────────────────────────────────────────────────┐
│                          CODER                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUTS                          OUTPUTS                        │
│  ───────                         ────────                       │
│  • task-breakdown.md (APPROVED)  • Implemented code             │
│  • advisor-suggestions.md        • Updated story file           │
│  • Story file                    • File list updates            │
│  • Context file (.xml)           • Debug log entries            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              IMPLEMENTATION LOOP                         │   │
│  │                                                          │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  FOR EACH TASK (in dependency order):            │   │   │
│  │  │                                                  │   │   │
│  │  │  1. Check dependencies complete                  │   │   │
│  │  │  2. FOR EACH SUBTASK:                            │   │   │
│  │  │     a. Read subtask description                  │   │   │
│  │  │     b. Implement change                          │   │   │
│  │  │     c. Verify expected output                    │   │   │
│  │  │     d. Mark subtask [x]                          │   │   │
│  │  │  3. Mark task [x]                                │   │   │
│  │  │  4. Update File List                             │   │   │
│  │  │                                                  │   │   │
│  │  │         ┌─────────────────────────┐              │   │   │
│  │  │         │    INVOKE DEBUGGER      │              │   │   │
│  │  │         │   (if auto_run enabled) │              │   │   │
│  │  │         └───────────┬─────────────┘              │   │   │
│  │  │                     │                            │   │   │
│  │  │         ┌───────────┴───────────┐                │   │   │
│  │  │         ▼                       ▼                │   │   │
│  │  │      [PASS]                  [FAIL]              │   │   │
│  │  │         │                       │                │   │   │
│  │  │    Next Task            Fix & Retry              │   │   │
│  │  │                                                  │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CONFIGURATION                                                  │
│  ─────────────                                                  │
│  • auto_run_debugger: true/false                               │
│  • commit_per_task: true/false                                 │
│  • strict_file_boundaries: true/false                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4. DEBUGGER (Validation Phase)

```
┌─────────────────────────────────────────────────────────────────┐
│                         DEBUGGER                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUTS                          OUTPUTS                        │
│  ───────                         ────────                       │
│  • Task ID (from Coder)          • debug-report.md              │
│  • Modified files list           • Status: PASS/FAIL/PARTIAL   │
│  • Story acceptance criteria     • Issue list (if FAIL)         │
│  • Test commands                 • Fix suggestions              │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 VALIDATION PIPELINE                      │   │
│  │                                                          │   │
│  │  ┌─────────────────┐                                    │   │
│  │  │  STATIC ANALYSIS │                                    │   │
│  │  │  • Linting       │──► ERROR / WARNING / INFO         │   │
│  │  │  • Type checking │                                    │   │
│  │  └─────────────────┘                                    │   │
│  │           │                                              │   │
│  │           ▼                                              │   │
│  │  ┌─────────────────┐                                    │   │
│  │  │  TEST EXECUTION  │                                    │   │
│  │  │  • Unit tests    │──► PASSED / FAILED / SKIPPED      │   │
│  │  │  • Integration   │                                    │   │
│  │  │  • Regression    │                                    │   │
│  │  └─────────────────┘                                    │   │
│  │           │                                              │   │
│  │           ▼                                              │   │
│  │  ┌─────────────────┐                                    │   │
│  │  │ SANDBOX EXECUTION│                                    │   │
│  │  │  • Run scenarios │──► OUTPUT / ERRORS / METRICS      │   │
│  │  │  • Capture output│                                    │   │
│  │  │  • Compare to AC │                                    │   │
│  │  └─────────────────┘                                    │   │
│  │           │                                              │   │
│  │           ▼                                              │   │
│  │  ┌─────────────────┐                                    │   │
│  │  │  ISSUE SEARCH    │  (if failures found)              │   │
│  │  │  • Similar errors│──► FIX SUGGESTIONS                │   │
│  │  │  • Pattern match │                                    │   │
│  │  └─────────────────┘                                    │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  RETURN STATUS                                                  │
│  ─────────────                                                  │
│  • PASS     ──► Coder proceeds to next task                    │
│  • FAIL     ──► Coder must fix and retry                       │
│  • PARTIAL  ──► Pass with warnings (non-blocking)              │
│                                                                 │
│  CONFIGURATION                                                  │
│  ─────────────                                                  │
│  • run_tests: true/false                                       │
│  • run_linting: true/false                                     │
│  • run_type_check: true/false                                  │
│  • sandbox_execution: true/false                               │
│  • search_similar_issues: true/false                           │
│  • max_fix_attempts: 3                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5. REPORTER (Completion Phase)

```
┌─────────────────────────────────────────────────────────────────┐
│                         REPORTER                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUTS                          OUTPUTS                        │
│  ───────                         ────────                       │
│  • Story file (completed)        • implementation-summary.md    │
│  • advisor-suggestions.md        • changelog.md                 │
│  • task-breakdown.md             • Updated story file           │
│  • debug-report.md                                              │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │               SUMMARY GENERATION                         │   │
│  │                                                          │   │
│  │  1. Gather all implementation artifacts                  │   │
│  │  2. Calculate metrics:                                   │   │
│  │     • Tasks completed                                    │   │
│  │     • Files modified                                     │   │
│  │     • Lines added/removed                                │   │
│  │     • Test coverage                                      │   │
│  │  3. Extract key decisions from advisor/dev notes         │   │
│  │  4. Map AC to implementation                             │   │
│  │  5. Generate executive summary                           │   │
│  │  6. Create changelog entry                               │   │
│  │  7. Update story file with references                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SUMMARY SECTIONS                                               │
│  ────────────────                                               │
│  • Executive Summary (tailored to audience)                    │
│  • Features Delivered (AC mapping)                             │
│  • Key Implementation Decisions                                │
│  • Files Changed                                               │
│  • Test Coverage                                               │
│  • Metrics                                                     │
│  • Known Limitations                                           │
│  • Future Considerations                                       │
│                                                                 │
│  CONFIGURATION                                                  │
│  ─────────────                                                  │
│  • summary_depth: brief | standard | detailed                  │
│  • include_code_snippets: true/false                           │
│  • include_test_coverage: true/false                           │
│  • include_metrics: true/false                                 │
│  • generate_changelog_entry: true/false                        │
│  • audience: technical | mixed | non-technical                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            DATA FLOW DIAGRAM                                 │
└─────────────────────────────────────────────────────────────────────────────┘

                              STORY FILE (.md)
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ▼               ▼               ▼
            ┌─────────────┐  ┌───────────┐  ┌─────────────┐
            │ Architecture│  │ Tech Spec │  │  UX Design  │
            │     .md     │  │    .md    │  │     .md     │
            └──────┬──────┘  └─────┬─────┘  └──────┬──────┘
                   │               │               │
                   └───────────────┼───────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │           ADVISOR           │
                    │                             │
                    │  + Optional: Codebase RAG   │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │  advisor-suggestions.md     │◄──── HUMAN REVIEW
                    │                             │
                    │  • Implementation approach  │
                    │  • Confidence ratings       │
                    │  • Risk assessment          │
                    │  • Decisions to make        │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │        TASK-PLANNER         │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
                    ▼                             ▼
     ┌─────────────────────────┐   ┌─────────────────────────┐
     │  task-breakdown.md      │   │ Story File (updated)    │◄── HUMAN REVIEW
     │                         │   │                         │
     │  • Task hierarchy       │   │ • Tasks/Subtasks section│
     │  • Dependencies         │   │ • Checkboxes [ ]        │
     │  • Complexity estimates │   │                         │
     └────────────┬────────────┘   └─────────────────────────┘
                  │
                  ▼
     ┌─────────────────────────┐
     │          CODER          │
     └────────────┬────────────┘
                  │
                  ▼
     ┌─────────────────────────────────────────┐
     │              CODER ◄──► DEBUGGER        │
     │                                         │
     │  ┌───────────────────────────────────┐  │
     │  │  Per Task:                        │  │
     │  │  1. Implement                     │  │
     │  │  2. Debugger validates            │  │
     │  │  3. PASS → next task              │  │
     │  │     FAIL → fix & retry            │  │
     │  └───────────────────────────────────┘  │
     │                                         │
     └────────────┬────────────────────────────┘
                  │
                  ▼
     ┌─────────────────────────┐
     │     debug-report.md     │
     │                         │
     │  • Validation results   │
     │  • Test outcomes        │
     │  • Issues & fixes       │
     └────────────┬────────────┘
                  │
                  ▼
     ┌─────────────────────────┐
     │         REPORTER        │
     └────────────┬────────────┘
                  │
     ┌────────────┴────────────┐
     │                         │
     ▼                         ▼
┌───────────────────┐  ┌───────────────────┐
│implementation-    │  │   changelog.md    │
│summary.md         │  │                   │
│                   │  │  • Added          │
│• Executive summary│  │  • Changed        │
│• Features         │  │  • Fixed          │
│• Decisions        │  │                   │
│• Metrics          │  │                   │
└───────────────────┘  └───────────────────┘
                  │
                  ▼
     ┌─────────────────────────┐
     │       story-done        │
     │                         │
     │  Status: DONE           │
     └─────────────────────────┘
```

---

## Artifact Locations

All MLE-Agent artifacts are stored in the `sprint_artifacts` directory:

```
{sprint_artifacts}/
├── {story_key}.md                      # Story file (updated throughout)
├── {story_key}.context.xml             # Story context (from story-context workflow)
├── {story_key}.advisor-suggestions.md  # Advisor output
├── {story_key}.task-breakdown.md       # Task planner output
├── {story_key}.debug-report.md         # Debugger output
├── {story_key}.implementation-summary.md # Reporter output
└── {story_key}.changelog.md            # Reporter changelog entry
```

---

## Configuration Reference

### Global Configuration (config.yaml)

```yaml
# MLE-Agent workflow settings
mle_agent:
  default_workflow: "mle"  # or "traditional"

  advisor:
    enable_rag: true
    data_preview_depth: "summary"
    search_scope: "relevant"

  planner:
    task_granularity: "fine"
    include_test_tasks: true
    estimate_complexity: true

  coder:
    auto_run_debugger: true
    commit_per_task: false
    strict_file_boundaries: true

  debugger:
    run_tests: true
    run_linting: true
    sandbox_execution: true
    max_fix_attempts: 3

  reporter:
    summary_depth: "standard"
    include_code_snippets: true
    generate_changelog_entry: true
    audience: "technical"
```

---

## Comparison: Traditional vs MLE-Agent

| Aspect | Traditional | MLE-Agent |
|--------|-------------|-----------|
| **Human Review Points** | 1 (code-review) | 2 (advisor + planner) |
| **Task Breakdown** | Implicit in story | Explicit, granular |
| **Validation** | At code-review | Per-task (continuous) |
| **Documentation** | Manual | Auto-generated |
| **Codebase Analysis** | Manual lookup | RAG-powered (optional) |
| **Best For** | Simple stories, fast turnaround | Complex stories, audit trails |

---

## Workflow Selection Guide

```
┌─────────────────────────────────────────────────────────────────┐
│                  WHICH WORKFLOW SHOULD I USE?                   │
└─────────────────────────────────────────────────────────────────┘

                         Story Complexity?
                              │
              ┌───────────────┴───────────────┐
              │                               │
           Simple                          Complex
              │                               │
              ▼                               ▼
    Clear implementation?          Multiple approaches?
              │                               │
         ┌────┴────┐                    ┌────┴────┐
         │         │                    │         │
        Yes       No                   Yes       No
         │         │                    │         │
         ▼         ▼                    ▼         ▼
    ┌─────────┐ ┌─────────┐       ┌─────────┐ ┌─────────┐
    │TRADITION│ │MLE-AGENT│       │MLE-AGENT│ │MLE-AGENT│
    │   AL    │ │         │       │         │ │         │
    └─────────┘ └─────────┘       └─────────┘ └─────────┘

    Need audit trail / documentation?
              │
         ┌────┴────┐
         │         │
        Yes       No
         │         │
         ▼         ▼
    ┌─────────┐ ┌─────────┐
    │MLE-AGENT│ │EITHER   │
    └─────────┘ └─────────┘
```

---

## Related Documentation

- [Phase 4 Implementation Workflows](./workflows-implementation.md)
- [DEV Agent Definition](../agents/dev.agent.yaml)
- [Scale Adaptive System](./scale-adaptive-system.md)
