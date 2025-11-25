# Coder Workflow Validation Checklist

## Pre-Execution Checks
- [ ] Task breakdown exists and is approved
- [ ] Story is marked ready-for-dev or in-progress
- [ ] All task dependencies are correctly ordered
- [ ] File paths in task breakdown are valid

## Implementation Quality
- [ ] All subtasks within a task are completed before marking task done
- [ ] Code follows project coding standards
- [ ] Error handling is implemented appropriately
- [ ] Type safety is maintained
- [ ] No hardcoded values that should be configurable
- [ ] Import statements follow project conventions

## File Management
- [ ] Only files listed in task breakdown are modified (if strict mode)
- [ ] File List in story is updated with all modified files
- [ ] No untracked files created without documentation

## Task Completion
- [ ] All subtask checkboxes marked [x]
- [ ] Task checkbox marked [x]
- [ ] Dev Agent Record updated with implementation notes
- [ ] Debugger invoked after each task (if auto-run enabled)

## Debugger Loop
- [ ] Debugger issues are addressed before proceeding
- [ ] Failed tasks are unmarked and re-implemented
- [ ] All debugger passes logged in Debug Log

## Final Validation
- [ ] All tasks completed
- [ ] Story status updated to implementation-complete
- [ ] Sprint status file updated
