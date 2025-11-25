# Reporter Workflow Instructions

```xml
<critical>The workflow execution engine is governed by: {project-root}/{bmad_folder}/core/tasks/workflow.xml</critical>
<critical>You MUST have already loaded and processed: {installed_path}/workflow.yaml</critical>
<critical>Communicate all responses in {communication_language} and language MUST be tailored to {user_skill_level}</critical>
<critical>Generate all documents in {document_output_language}</critical>
<critical>This workflow produces documentation ONLY - no code changes</critical>
<critical>Tailor output to {{reporter_config.audience}}</critical>

<workflow>

  <step n="1" goal="Gather implementation artifacts">
    <check if="{{story_path}} is provided">
      <action>Use {{story_path}} directly</action>
      <action>Extract story_key from filename</action>
      <goto>load_artifacts</goto>
    </check>

    <action>Load sprint-status.yaml</action>
    <action>Find story with status "implementation-complete" or "review"</action>

    <check if="no completed story found">
      <output>📋 No stories ready for reporting
**Options:**
1. Complete implementation with `coder` and `debugger` first
2. Specify story path directly
      </output>
      <action>HALT</action>
    </check>

    <action>Read COMPLETE story file</action>

    <anchor id="load_artifacts" />

    <action>Load all implementation artifacts:
      - Story file (required)
      - Advisor suggestions: {{advisor_suggestions}}
      - Task breakdown: {{task_breakdown}}
      - Debug report: {{debug_report}}
    </action>

    <action>Parse story sections:
      - Title and description
      - Acceptance criteria (with completion status)
      - Tasks/Subtasks (all should be checked)
      - File List (all modified files)
      - Dev Agent Record (implementation notes)
      - Change Log
    </action>
  </step>

  <step n="2" goal="Analyze implementation scope">
    <action>Calculate implementation metrics:
      - Total tasks completed
      - Total subtasks completed
      - Files created vs modified vs deleted
      - Lines of code added/changed (approximate from diffs)
    </action>

    <check if="{{reporter_config.include_test_coverage}} == true">
      <action>Extract test coverage information:
        - New tests added
        - Test pass rate
        - Coverage percentage (if available)
      </action>
    </check>

    <action>Identify key implementation decisions from:
      - Advisor suggestions (chosen approach)
      - Dev Agent Record notes
      - Code patterns used
    </action>

    <action>Map acceptance criteria to implementation:
      - Which AC is fulfilled by which files
      - Verification approach for each AC
    </action>
  </step>

  <step n="3" goal="Generate implementation summary">
    <template name="implementation-summary">
# Implementation Summary: {{story_key}}

**Generated:** {{date}}
**Story:** {{story_title}}
**Status:** Complete

## Executive Summary

{{#if audience == "non-technical"}}
[Plain language summary of what was built and why it matters]
{{else}}
[Technical summary of implementation approach and key decisions]
{{/if}}

## What Was Implemented

### Features Delivered
{{#each acceptance_criteria}}
- **{{ac_id}}:** {{description}} ✅
  - Implementation: {{implementation_summary}}
  - Verification: {{verification_method}}
{{/each}}

### Key Implementation Decisions

| Decision | Rationale | Alternative Considered |
|----------|-----------|----------------------|
{{#each key_decisions}}
| {{decision}} | {{rationale}} | {{alternative}} |
{{/each}}

## Technical Details

### Architecture Impact
[How this implementation fits into the overall architecture]

### Files Changed

| File | Action | Purpose |
|------|--------|---------|
{{#each file_list}}
| `{{path}}` | {{action}} | {{purpose}} |
{{/each}}

{{#if include_code_snippets}}
### Key Code Snippets

#### [Component/Function Name]
```{{language}}
[Relevant code snippet showing key implementation]
```
**Purpose:** [Explanation]
{{/if}}

### Dependencies

**Added:**
{{#each added_deps}}
- `{{name}}@{{version}}` - {{purpose}}
{{/each}}

**No new dependencies** (if none added)

## Testing

### Test Coverage
- **Unit Tests:** {{unit_test_count}} ({{unit_test_new}} new)
- **Integration Tests:** {{integration_test_count}} ({{integration_test_new}} new)
- **E2E Tests:** {{e2e_test_count}} ({{e2e_test_new}} new)

### Test Results
- **Pass Rate:** {{pass_rate}}%
- **Coverage:** {{coverage}}% (if available)

### Key Test Cases
{{#each key_tests}}
- `{{test_name}}`: {{description}}
{{/each}}

## Metrics

| Metric | Value |
|--------|-------|
| Tasks Completed | {{task_count}} |
| Files Modified | {{files_modified}} |
| Lines Added | ~{{lines_added}} |
| Lines Removed | ~{{lines_removed}} |
| Test Pass Rate | {{pass_rate}}% |

## Known Limitations

{{#each limitations}}
- {{description}} (Mitigation: {{mitigation}})
{{/each}}

## Future Considerations

{{#each future_items}}
- {{description}}
{{/each}}

---

## Artifact References

- Advisor Suggestions: {{advisor_suggestions}}
- Task Breakdown: {{task_breakdown}}
- Debug Report: {{debug_report}}
- Story File: {{story_file}}

---
**Implementation Complete** | Ready for Code Review
    </template>

    <action>Generate summary using template</action>
    <action>Adjust detail level based on {{reporter_config.summary_depth}}:
      - brief: Executive summary + Features Delivered only
      - standard: Full template
      - detailed: Add code snippets, full test list, detailed metrics
    </action>
    <action>Write to: {{implementation_summary}}</action>
  </step>

  <step n="4" goal="Generate changelog entry">
    <check if="{{reporter_config.generate_changelog_entry}} == true">
      <template name="changelog-entry">
## [{{story_key}}] - {{date}}

### Added
{{#each added_features}}
- {{description}}
{{/each}}

### Changed
{{#each changed_features}}
- {{description}}
{{/each}}

### Fixed
{{#each fixed_issues}}
- {{description}}
{{/each}}

### Technical Notes
- {{technical_note}}
      </template>

      <action>Generate changelog entry</action>
      <action>Write to: {{changelog_entry}}</action>
    </check>
  </step>

  <step n="5" goal="Update story with summary reference">
    <action>Add to story Dev Agent Record:
      - Implementation Summary: {{implementation_summary}}
      - Changelog Entry: {{changelog_entry}}
      - Reporter Run Date: {{date}}
    </action>
    <action>Add summary reference to story Change Log section</action>
    <action>Save story file</action>
  </step>

  <step n="6" goal="Present summary and next steps">
    <output>
## 📊 Reporter Complete

**Story:** {{story_key}}
**Implementation Summary:** {{implementation_summary}}
{{#if generate_changelog_entry}}
**Changelog Entry:** {{changelog_entry}}
{{/if}}

### Quick Stats
- **Tasks:** {{task_count}} completed
- **Files:** {{files_modified}} modified
- **Tests:** {{pass_rate}}% passing

### Summary
{{executive_summary}}

---

**🎯 Story Implementation Complete**

**Next Steps:**
1. Run `code-review` for senior developer review
2. After review passes: Run `story-done` to mark complete
3. Optional: Share implementation summary with stakeholders

**Alternative Flow:**
- If no code review needed: Run `story-done` directly
    </output>
  </step>

</workflow>
```
