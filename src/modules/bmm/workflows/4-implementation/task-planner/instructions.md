# Task Planner Workflow Instructions

```xml
<critical>The workflow execution engine is governed by: {project-root}/{bmad_folder}/core/tasks/workflow.xml</critical>
<critical>You MUST have already loaded and processed: {installed_path}/workflow.yaml</critical>
<critical>Communicate all responses in {communication_language} and language MUST be tailored to {user_skill_level}</critical>
<critical>Generate all documents in {document_output_language}</critical>
<critical>This workflow transforms advisor suggestions into executable tasks</critical>
<critical>Human Review is REQUIRED before tasks proceed to Coder</critical>

<workflow>

  <step n="1" goal="Load story and advisor suggestions">
    <check if="{{story_path}} is provided">
      <action>Use {{story_path}} directly</action>
      <action>Extract story_key from filename</action>
      <goto>load_suggestions</goto>
    </check>

    <action>Load sprint-status.yaml to find story with completed advisor analysis</action>
    <action>Look for story with advisor suggestions file present</action>

    <check if="no story with advisor suggestions found">
      <output>📋 No stories with advisor suggestions found
**Options:**
1. Run `advisor` workflow first to generate suggestions
2. Specify story path directly
      </output>
      <action>HALT</action>
    </check>

    <action>Store story_key for reference</action>
    <action>Read COMPLETE story file</action>

    <anchor id="load_suggestions" />

    <action>Load advisor suggestions from: {{advisor_suggestions}}</action>
    <check if="advisor suggestions file not found">
      <output>⚠️ Advisor suggestions not found at: {{advisor_suggestions}}
Run `advisor` workflow first to generate suggestions.
      </output>
      <action>HALT</action>
    </check>

    <action>Verify suggestions have APPROVED status (human reviewed)</action>
    <check if="suggestions status is AWAITING_HUMAN_REVIEW">
      <output>⏸️ **Human Review Required**

The advisor suggestions have not been reviewed yet.
Please review: {{advisor_suggestions}}

After review:
1. Update status to APPROVED
2. Resolve any flagged decisions
3. Run `task-planner` again
      </output>
      <action>HALT</action>
    </check>

    <action>Parse approved implementation approach from suggestions</action>
  </step>

  <step n="2" goal="Analyze implementation scope">
    <invoke-protocol name="discover_inputs" />

    <action>Load context file if available: {{context_file}}</action>
    <action>Map acceptance criteria to implementation requirements</action>
    <action>Identify file creation/modification scope from suggestions</action>
    <action>Determine test coverage requirements</action>
    <action>Identify dependencies between implementation steps</action>
  </step>

  <step n="3" goal="Generate task breakdown">
    <action>Create hierarchical task structure following this pattern:
      - Each AC maps to one or more Tasks
      - Each Task has clear completion criteria
      - Subtasks are atomic, completable units of work
      - Tasks are ordered by dependency (independent tasks first)
    </action>

    <action>For each task, determine:
      - Task ID (format: T1, T2, T3...)
      - Description (what needs to be done)
      - Acceptance Criteria mapping (which AC it fulfills)
      - Files involved (create/modify/delete)
      - Dependencies (which tasks must complete first)
      - Complexity estimate (if {{planner_config.estimate_complexity}} is true): S/M/L/XL
    </action>

    <action>For each subtask, determine:
      - Subtask ID (format: T1.1, T1.2...)
      - Atomic action description
      - Expected output/result
      - Verification method
    </action>

    <check if="{{planner_config.include_test_tasks}} == true">
      <action>Add corresponding test tasks for each implementation task:
        - Unit tests for new functions/classes
        - Integration tests for component interactions
        - Update existing tests if modifying code
      </action>
    </check>

    <action>Validate task graph for:
      - No circular dependencies
      - All dependencies reference valid task IDs
      - Complete coverage of all acceptance criteria
    </action>
  </step>

  <step n="4" goal="Create task breakdown document">
    <action>Generate task breakdown document at: {{output_file}}</action>

    <template name="task-breakdown">
# Task Breakdown: {{story_key}}

**Generated:** {{date}}
**Story:** {{story_title}}
**Advisor Suggestions:** {{advisor_suggestions}}
**Granularity:** {{planner_config.task_granularity}}

## Acceptance Criteria Coverage

| AC ID | Description | Tasks |
|-------|-------------|-------|
| AC-1 | [criteria] | T1, T3 |
| AC-2 | [criteria] | T2, T4 |

## Task Dependency Graph

```
T1 (Setup) ─┬─► T2 (Core Logic)
            │
            └─► T3 (UI Component) ─► T4 (Integration)
                                          │
T5 (Tests) ◄──────────────────────────────┘
```

## Tasks

### T1: [Task Title] [Complexity: S/M/L/XL]

**Description:** [Clear description of what needs to be done]
**AC Coverage:** AC-1, AC-3
**Dependencies:** None
**Files:**
- CREATE: `path/to/new/file.ts`
- MODIFY: `path/to/existing/file.ts`

**Subtasks:**
- [ ] T1.1: [Atomic action] → [Expected result]
- [ ] T1.2: [Atomic action] → [Expected result]
- [ ] T1.3: [Atomic action] → [Expected result]

**Verification:**
- [ ] [How to verify this task is complete]

---

### T2: [Task Title] [Complexity: S/M/L/XL]

[Continue for all tasks...]

---

## Test Tasks

### TT1: Unit Tests for T1

**Covers:** T1 implementation
**Test File:** `tests/unit/[file].test.ts`

**Test Cases:**
- [ ] TT1.1: [Test case description]
- [ ] TT1.2: [Test case description]

---

## Implementation Order

1. **Phase 1 (No dependencies):** T1
2. **Phase 2 (Depends on Phase 1):** T2, T3
3. **Phase 3 (Depends on Phase 2):** T4
4. **Phase 4 (Final):** T5 (Tests), TT1, TT2

## Complexity Summary

| Complexity | Count | Tasks |
|------------|-------|-------|
| Small (S) | 2 | T1, T5 |
| Medium (M) | 2 | T2, T3 |
| Large (L) | 1 | T4 |
| Extra Large (XL) | 0 | - |

---
**Status:** AWAITING_HUMAN_REVIEW
**Next Workflow:** coder (after approval)
    </template>

    <action>Write task breakdown using template</action>
    <action>Save to {{output_file}}</action>
  </step>

  <step n="5" goal="Update story file with task breakdown">
    <action>Read current story file</action>
    <action>Replace or create Tasks/Subtasks section with generated tasks</action>
    <action>Use checkbox format: - [ ] for all tasks and subtasks</action>
    <action>Preserve all other story sections</action>
    <action>Add Planner reference to Dev Agent Record:
      - Task Breakdown: {{output_file}}
      - Planner Run Date: {{date}}
      - Status: Pending Human Review
    </action>
    <action>Save updated story file</action>
  </step>

  <step n="6" goal="Request human review">
    <output>
## 📋 Task Breakdown Complete

**Story:** {{story_key}}
**Task Breakdown Document:** {{output_file}}
**Story File Updated:** Yes (Tasks/Subtasks section)

### Summary
- **Total Tasks:** {{task_count}}
- **Total Subtasks:** {{subtask_count}}
- **Test Tasks:** {{test_task_count}}
- **Estimated Complexity:** {{complexity_summary}}

### Implementation Phases
[List implementation phases with task groupings]

---

**⏸️ HUMAN REVIEW REQUIRED**

Please review the task breakdown and:
1. Verify task ordering and dependencies are correct
2. Confirm complexity estimates are reasonable
3. Add any missing tasks or subtasks
4. Approve task granularity level

**Next Steps:**
- After approval: Run `coder` to begin implementation
- To modify: Edit story file Tasks/Subtasks section directly
- To regenerate: Modify advisor suggestions and run `task-planner` again
    </output>

    <action>HALT - Wait for human review before proceeding to coder</action>
  </step>

</workflow>
```
