# Advisor Workflow Instructions

```xml
<critical>The workflow execution engine is governed by: {project-root}/{bmad_folder}/core/tasks/workflow.xml</critical>
<critical>You MUST have already loaded and processed: {installed_path}/workflow.yaml</critical>
<critical>Communicate all responses in {communication_language} and language MUST be tailored to {user_skill_level}</critical>
<critical>Generate all documents in {document_output_language}</critical>
<critical>This workflow produces SUGGESTIONS only - actual task breakdown happens in task-planner workflow</critical>
<critical>Human Review is REQUIRED before suggestions proceed to Planner</critical>

<workflow>

  <step n="1" goal="Load story and identify requirements">
    <check if="{{story_path}} is provided">
      <action>Use {{story_path}} directly</action>
      <action>Read COMPLETE story file</action>
      <action>Extract story_key from filename or metadata</action>
      <goto>requirements_analysis</goto>
    </check>

    <critical>MUST read COMPLETE sprint-status.yaml file from start to end to preserve order</critical>
    <action>Load the FULL file: {{output_folder}}/sprint-status.yaml</action>
    <action>Find the FIRST story where Status equals "ready-for-dev" or "drafted"</action>

    <check if="no suitable story found">
      <output>📋 No stories ready for advisor analysis in sprint-status.yaml
**Options:**
1. Run `create-story` to create a new story from the epic backlog
2. Check {output_folder}/sprint-status.yaml to see current sprint status
      </output>
      <action>HALT</action>
    </check>

    <action>Store the found story_key for later reference</action>
    <action>Find matching story file in {{story_dir}} using story_key pattern: {{story_key}}.md</action>
    <action>Read COMPLETE story file</action>

    <anchor id="requirements_analysis" />
    <action>Parse sections: Story, Acceptance Criteria, Tasks/Subtasks (if any), Dev Notes, Technical Constraints</action>
  </step>

  <step n="2" goal="Load dataset and context (RAG integration)">
    <invoke-protocol name="discover_inputs" />
    <note>Available context: {architecture_content}, {tech_spec_content}, {ux_design_content}, {epics_content}, {document_project_content}</note>

    <action>Check if context file exists at: {{story_dir}}/{{story_key}}.context.xml</action>
    <check if="context file exists">
      <action>Read and parse context file as primary knowledge base</action>
    </check>

    <check if="{{advisor_config.enable_rag}} == true">
      <action>Initialize Project RAG search capabilities</action>
      <action>Index relevant codebase sections based on story requirements</action>
      <action>Prepare data preview functions for implementation analysis</action>
      <output>🔍 **RAG Integration Active**
- Codebase search: enabled
- Data preview: {{advisor_config.data_preview_depth}}
- Search scope: {{advisor_config.search_scope}}
      </output>
    </check>

    <check if="{{advisor_config.enable_rag}} == false">
      <output>ℹ️ **RAG Integration Disabled**
Proceeding with story context and architecture docs only.
      </output>
    </check>
  </step>

  <step n="3" goal="Analyze requirements and generate suggestions">
    <action>Analyze story acceptance criteria against existing codebase patterns</action>
    <action>Identify reusable components, interfaces, and patterns from architecture</action>
    <action>Map story requirements to technical implementation approaches</action>

    <check if="{{advisor_config.enable_rag}} == true">
      <action>Search codebase for similar implementations</action>
      <action>Identify existing functions, classes, modules that can be leveraged</action>
      <action>Find relevant test patterns from existing test suites</action>
      <action>Document file dependencies and import chains</action>
    </check>

    <action>Generate implementation suggestions covering:
      - Recommended implementation approach (with rationale)
      - Files to create/modify (with specific paths)
      - Existing code to reuse (with file:line references)
      - Potential risks or blockers
      - Testing strategy recommendations
      - Alternative approaches (if multiple viable options exist)
    </action>

    <action>Rate each suggestion with confidence level: HIGH | MEDIUM | LOW</action>
    <action>Flag any suggestions that require human decision (architecture choices, new dependencies)</action>
  </step>

  <step n="4" goal="Create advisor suggestions document">
    <action>Create structured suggestions document at: {{output_file}}</action>

    <template name="advisor-suggestions">
# Advisor Suggestions: {{story_key}}

**Generated:** {{date}}
**Story:** {{story_title}}
**RAG Integration:** {{advisor_config.enable_rag}}

## Executive Summary

[2-3 sentence summary of recommended approach]

## Implementation Suggestions

### Primary Approach (Confidence: [HIGH/MEDIUM/LOW])

**Rationale:** [Why this approach is recommended]

**Implementation Strategy:**
1. [Step-by-step implementation guidance]
2. [...]

**Files to Modify:**
| File | Action | Purpose |
|------|--------|---------|
| path/to/file.ts | Modify | [reason] |
| path/to/new.ts | Create | [reason] |

**Existing Code to Reuse:**
- `path/to/module.ts:42` - [function/class name] - [how to use]
- [...]

### Alternative Approaches

[If applicable, list 1-2 alternative approaches with trade-offs]

## Risk Assessment

| Risk | Severity | Mitigation |
|------|----------|------------|
| [risk description] | HIGH/MED/LOW | [mitigation strategy] |

## Testing Strategy

- **Unit Tests:** [recommendations]
- **Integration Tests:** [recommendations]
- **E2E Tests:** [recommendations]

## Decisions Required (Human Review)

- [ ] [Decision 1 - with options and trade-offs]
- [ ] [Decision 2 - with options and trade-offs]

## Dependencies

**New Dependencies Required:** [list or "None"]
**Existing Dependencies Leveraged:** [list]

---
**Status:** AWAITING_HUMAN_REVIEW
**Next Workflow:** task-planner (after approval)
    </template>

    <action>Write suggestions document using template</action>
    <action>Save document to {{output_file}}</action>
  </step>

  <step n="5" goal="Update story and request human review">
    <action>Add advisor reference to story file Dev Agent Record section:
      - Advisor Suggestions: {{output_file}}
      - Advisor Run Date: {{date}}
      - Status: Pending Human Review
    </action>

    <output>
## 📋 Advisor Analysis Complete

**Story:** {{story_key}}
**Suggestions Document:** {{output_file}}

### Summary
[Brief summary of primary recommendation]

### Decisions Required
[List key decisions that need human input]

---

**⏸️ HUMAN REVIEW REQUIRED**

Please review the suggestions document and:
1. Approve the primary approach OR select an alternative
2. Make decisions on flagged items
3. Add any additional context or constraints

**Next Steps:**
- After review: Run `task-planner` to break suggestions into executable tasks
- To modify: Edit the suggestions document directly, then run `task-planner`
- To reject: Run `advisor` again with additional context or constraints
    </output>

    <action>HALT - Wait for human review before proceeding to task-planner</action>
  </step>

</workflow>
```
