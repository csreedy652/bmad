# Coder Workflow Instructions

```xml
<critical>The workflow execution engine is governed by: {project-root}/{bmad_folder}/core/tasks/workflow.xml</critical>
<critical>You MUST have already loaded and processed: {installed_path}/workflow.yaml</critical>
<critical>Communicate all responses in {communication_language} and language MUST be tailored to {user_skill_level}</critical>
<critical>Generate all documents in {document_output_language}</critical>
<critical>Focus ONLY on code implementation - debugging/validation is handled by debugger workflow</critical>
<critical>Execute continuously until all tasks complete or debugger returns blocking issues</critical>
<critical>Only modify files specified in task breakdown unless strictly necessary</critical>

<workflow>

  <step n="1" goal="Load story and task breakdown">
    <check if="{{story_path}} is provided">
      <action>Use {{story_path}} directly</action>
      <action>Extract story_key from filename</action>
      <goto>load_tasks</goto>
    </check>

    <action>Load sprint-status.yaml</action>
    <action>Find story with status "ready-for-dev" or "in-progress" that has approved task breakdown</action>

    <check if="no suitable story found">
      <output>📋 No stories ready for coding
**Options:**
1. Run `advisor` → `task-planner` workflow chain first
2. Mark a story as ready-for-dev in sprint-status.yaml
      </output>
      <action>HALT</action>
    </check>

    <action>Read COMPLETE story file</action>

    <anchor id="load_tasks" />

    <action>Load task breakdown from: {{task_breakdown}}</action>
    <check if="task breakdown not found">
      <output>⚠️ Task breakdown not found at: {{task_breakdown}}
Run `task-planner` workflow first.
      </output>
      <action>HALT</action>
    </check>

    <action>Load advisor suggestions from: {{advisor_suggestions}} (for context)</action>
    <action>Load context file if exists: {{context_file}}</action>

    <action>Parse task list and identify first incomplete task (unchecked [ ])</action>
    <check if="no incomplete tasks">
      <goto>completion</goto>
    </check>

    <action>Mark story as in-progress in sprint-status.yaml if not already</action>
  </step>

  <step n="2" goal="Load project context">
    <invoke-protocol name="discover_inputs" />
    <note>Available: {architecture_content}, {tech_spec_content}, {ux_design_content}</note>

    <action>Pin the following to active memory:
      - Story acceptance criteria
      - Current task and its subtasks
      - Files to create/modify (from task breakdown)
      - Relevant code patterns from advisor suggestions
    </action>
  </step>

  <step n="3" goal="Implement current task" tag="implementation-loop">
    <action>Read current task details:
      - Task ID and description
      - Subtasks list
      - Files involved (CREATE/MODIFY/DELETE)
      - Dependencies (verify all dependencies are complete)
    </action>

    <check if="task has incomplete dependencies">
      <output>⚠️ Task {{task_id}} has incomplete dependencies: {{missing_deps}}
Switching to first incomplete dependency task.
      </output>
      <action>Set current_task to first incomplete dependency</action>
      <goto>implementation-loop</goto>
    </check>

    <action>For each subtask in order:
      1. Read subtask description and expected output
      2. Implement the change following codebase patterns
      3. Verify implementation matches expected output
      4. Mark subtask checkbox [x] in story file
    </action>

    <check if="{{coder_config.strict_file_boundaries}} == true">
      <action>Verify all changes are within files listed in task breakdown</action>
      <check if="need to modify unlisted file">
        <output>⚠️ Implementation requires modifying unlisted file: {{file_path}}
**Options:**
1. Approve modification and continue
2. Update task breakdown first
3. Find alternative approach
        </output>
        <action>ASK user for approval</action>
      </check>
    </check>

    <action>Ensure code follows:
      - Project coding standards (from architecture/context)
      - Error handling patterns
      - Type safety requirements
      - Import conventions
    </action>

    <action>Mark task checkbox [x] in story file when all subtasks complete</action>
    <action>Update File List section in story with modified files</action>
    <action>Add brief implementation note to Dev Agent Record → Debug Log</action>
  </step>

  <step n="4" goal="Invoke debugger for validation">
    <check if="{{coder_config.auto_run_debugger}} == true">
      <output>🔍 **Invoking Debugger**
Task {{task_id}} implementation complete. Running validation...
      </output>

      <action>Prepare debugger context:
        - Task ID and description
        - Files modified in this task
        - Expected behavior from acceptance criteria
        - Test commands to run
      </action>

      <invoke-workflow name="debugger">
        <param name="task_id">{{task_id}}</param>
        <param name="story_key">{{story_key}}</param>
        <param name="modified_files">{{modified_files}}</param>
      </invoke-workflow>

      <check if="debugger returns PASS">
        <action>Log: "✅ Task {{task_id}} passed debugger validation"</action>
        <goto>next_task</goto>
      </check>

      <check if="debugger returns FAIL">
        <action>Parse debugger failure report</action>
        <action>Identify specific issues to fix</action>
        <action>Unmark task checkbox [ ] in story file</action>
        <output>🔧 **Debugger Found Issues**

{{debugger_report}}

Addressing issues and re-implementing...
        </output>
        <goto>implementation-loop</goto>
      </check>
    </check>

    <check if="{{coder_config.auto_run_debugger}} == false">
      <output>ℹ️ Auto-debugger disabled. Proceeding to next task.
Run `debugger` manually to validate implementation.
      </output>
      <goto>next_task</goto>
    </check>
  </step>

  <step n="5" goal="Advance to next task" tag="next_task">
    <check if="{{coder_config.commit_per_task}} == true">
      <action>Create git commit for completed task:
        - Message: "{{story_key}}: Complete {{task_id}} - {{task_description}}"
        - Stage only files in task's file list
      </action>
    </check>

    <action>Find next incomplete task in task breakdown</action>

    <check if="more incomplete tasks exist">
      <action>Set current_task to next incomplete task</action>
      <goto>implementation-loop</goto>
    </check>

    <check if="no more tasks">
      <goto>completion</goto>
    </check>
  </step>

  <step n="6" goal="Story implementation complete" tag="completion">
    <action>Verify ALL tasks are marked [x] in story file</action>
    <action>Verify ALL acceptance criteria have corresponding completed tasks</action>
    <action>Update Dev Agent Record with implementation summary</action>

    <action>Update story Status to: implementation-complete</action>
    <action>Update sprint-status.yaml: story status → "implementation-complete"</action>

    <output>
## ✅ Coder Workflow Complete

**Story:** {{story_key}}
**Tasks Completed:** {{completed_task_count}}/{{total_task_count}}
**Files Modified:** {{modified_file_count}}

### Implementation Summary
[Brief summary of what was implemented]

### Files Changed
{{file_list}}

---

**Next Steps:**
1. Run `debugger` for final validation (if not auto-run)
2. After debugger passes: Run `reporter` to generate summary
3. After reporter: Story ready for code-review or story-done
    </output>
  </step>

</workflow>
```
