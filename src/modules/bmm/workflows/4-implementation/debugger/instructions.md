# Debugger Workflow Instructions

```xml
<critical>The workflow execution engine is governed by: {project-root}/{bmad_folder}/core/tasks/workflow.xml</critical>
<critical>You MUST have already loaded and processed: {installed_path}/workflow.yaml</critical>
<critical>Communicate all responses in {communication_language} and language MUST be tailored to {user_skill_level}</critical>
<critical>This workflow validates implementation through execution, NOT through code review</critical>
<critical>Use sandbox execution to safely test code behavior</critical>
<critical>Return structured results for coder to act upon</critical>

<workflow>

  <step n="1" goal="Identify validation scope">
    <check if="{{task_id}} is provided">
      <action>Focus validation on specific task: {{task_id}}</action>
      <action>Use {{modified_files}} as file scope</action>
      <goto>setup_sandbox</goto>
    </check>

    <action>Load story file and identify all implementation-complete tasks</action>
    <action>Gather all modified files from File List section</action>
    <action>Set validation scope to full story</action>

    <anchor id="setup_sandbox" />
  </step>

  <step n="2" goal="Setup sandbox execution environment">
    <check if="{{debugger_config.sandbox_execution}} == true">
      <action>Initialize sandbox environment:
        - Create isolated execution context
        - Copy relevant source files
        - Setup mock dependencies if needed
        - Configure test database/services if required
      </action>
      <output>🏗️ **Sandbox Environment Ready**
Validation scope: {{validation_scope}}
Files: {{file_count}}
      </output>
    </check>

    <check if="{{debugger_config.sandbox_execution}} == false">
      <output>ℹ️ Sandbox disabled. Running validation in main environment.
      </output>
    </check>
  </step>

  <step n="3" goal="Run static analysis">
    <action>Initialize validation results structure:
      - linting: { status, issues: [] }
      - type_check: { status, errors: [] }
      - tests: { status, passed, failed, errors: [] }
      - execution: { status, output, errors: [] }
    </action>

    <check if="{{debugger_config.run_linting}} == true">
      <action>Detect lint command:
        - Check for eslint, prettier, pylint, rustfmt, etc.
        - Use {{debugger_config.lint_command}} if provided
      </action>
      <action>Run linting on modified files</action>
      <action>Parse lint output and categorize issues:
        - ERROR: Must fix before proceeding
        - WARNING: Should fix, but not blocking
        - INFO: Optional improvements
      </action>
      <action>Store results in validation_results.linting</action>
    </check>

    <check if="{{debugger_config.run_type_check}} == true">
      <action>Detect type check command:
        - Check for tsc, mypy, cargo check, etc.
        - Use {{debugger_config.type_check_command}} if provided
      </action>
      <action>Run type checking on modified files</action>
      <action>Parse type errors and store in validation_results.type_check</action>
    </check>
  </step>

  <step n="4" goal="Run test suite">
    <check if="{{debugger_config.run_tests}} == true">
      <action>Detect test command:
        - Check for jest, pytest, cargo test, go test, etc.
        - Use {{debugger_config.test_command}} if provided
        - Look for package.json scripts, Makefile, etc.
      </action>

      <action>Run test suite with focus on modified code:
        - Unit tests for modified functions/classes
        - Integration tests touching modified modules
        - Regression tests for affected areas
      </action>

      <action>Parse test output:
        - Count passed/failed/skipped
        - Extract failure messages and stack traces
        - Identify flaky tests vs actual failures
      </action>

      <action>Store results in validation_results.tests</action>

      <check if="tests fail">
        <check if="{{debugger_config.search_similar_issues}} == true">
          <action>Search codebase for similar error patterns</action>
          <action>Look for:
            - Similar function signatures with correct usage
            - Test fixtures that might be missing
            - Configuration that might need updating
          </action>
          <action>Add search findings to validation_results.tests.suggestions</action>
        </check>
      </check>
    </check>
  </step>

  <step n="5" goal="Execute code in sandbox">
    <check if="{{debugger_config.sandbox_execution}} == true">
      <action>Prepare execution scenarios based on story acceptance criteria</action>
      <action>For each scenario:
        - Setup input data
        - Execute code path
        - Capture output and side effects
        - Compare against expected behavior
      </action>

      <action>Log execution results:
        - stdout/stderr capture
        - Return values
        - State changes
        - Performance metrics (if relevant)
      </action>

      <action>Store results in validation_results.execution</action>

      <check if="execution fails or produces unexpected output">
        <action>Analyze failure:
          - Identify root cause
          - Trace execution path
          - Find divergence from expected behavior
        </action>
        <action>Add analysis to validation_results.execution.analysis</action>
      </check>
    </check>
  </step>

  <step n="6" goal="Generate validation report">
    <action>Aggregate all validation results</action>
    <action>Determine overall status:
      - PASS: All checks pass, no blocking issues
      - FAIL: One or more blocking issues found
      - PARTIAL: Non-blocking issues found (warnings only)
    </action>

    <template name="debug-report">
# Debugger Validation Report: {{story_key}}

**Generated:** {{date}}
**Task Scope:** {{task_id || "Full Story"}}
**Overall Status:** {{overall_status}}

## Validation Summary

| Check | Status | Issues |
|-------|--------|--------|
| Linting | {{linting.status}} | {{linting.issue_count}} |
| Type Check | {{type_check.status}} | {{type_check.error_count}} |
| Tests | {{tests.status}} | {{tests.failed}}/{{tests.total}} failed |
| Execution | {{execution.status}} | {{execution.error_count}} |

## Blocking Issues

[List all ERROR-level issues that must be fixed]

### Issue 1: [Title]
**Source:** [linting/type_check/tests/execution]
**File:** {{file_path}}:{{line_number}}
**Description:** {{description}}
**Suggested Fix:** {{suggestion}}

---

## Warnings (Non-Blocking)

[List WARNING-level issues]

---

## Test Results

**Passed:** {{tests.passed}}
**Failed:** {{tests.failed}}
**Skipped:** {{tests.skipped}}

### Failed Tests

{{#each failed_tests}}
#### {{test_name}}
**File:** {{test_file}}
**Error:**
```
{{error_message}}
```
**Suggestion:** {{suggestion}}
{{/each}}

---

## Execution Results

{{#if sandbox_execution}}
### Scenarios Tested
{{#each execution_scenarios}}
- **{{scenario_name}}:** {{status}} - {{result_summary}}
{{/each}}
{{/if}}

---

## Search Findings

[Similar patterns found in codebase that might help fix issues]

---

**Recommendation:** {{recommendation}}
    </template>

    <action>Write debug report to: {{debug_report}}</action>
  </step>

  <step n="7" goal="Return results to coder or complete">
    <check if="overall_status == PASS">
      <output>
## ✅ Debugger Validation Passed

**Story:** {{story_key}}
**Task:** {{task_id || "All Tasks"}}

All validations passed:
- Linting: ✅
- Type Check: ✅
- Tests: ✅ ({{tests.passed}}/{{tests.total}})
- Execution: ✅

**Next:** Proceed to next task or run `reporter`
      </output>
      <action>Return status: PASS</action>
    </check>

    <check if="overall_status == FAIL">
      <output>
## ❌ Debugger Validation Failed

**Story:** {{story_key}}
**Task:** {{task_id || "All Tasks"}}
**Report:** {{debug_report}}

### Blocking Issues ({{blocking_count}})

{{#each blocking_issues}}
**{{index}}. {{title}}**
- File: {{file}}:{{line}}
- Fix: {{suggestion}}
{{/each}}

---

**Action Required:** Fix blocking issues and run `coder` again
      </output>
      <action>Return status: FAIL with issue list</action>
    </check>

    <check if="overall_status == PARTIAL">
      <output>
## ⚠️ Debugger Validation Passed with Warnings

**Story:** {{story_key}}
**Task:** {{task_id || "All Tasks"}}

Blocking checks passed, but {{warning_count}} warnings found.
See report for details: {{debug_report}}

**Recommendation:** Address warnings before final submission
**Next:** Proceed to next task or run `reporter`
      </output>
      <action>Return status: PASS (with warnings)</action>
    </check>
  </step>

</workflow>
```
