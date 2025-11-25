# Task Planner Workflow Validation Checklist

## Pre-Execution Checks
- [ ] Advisor suggestions file exists and is accessible
- [ ] Advisor suggestions have been human reviewed (APPROVED status)
- [ ] Story file is accessible
- [ ] All flagged decisions in advisor suggestions are resolved

## Task Breakdown Quality
- [ ] Every acceptance criterion maps to at least one task
- [ ] Tasks are ordered by dependency (no circular dependencies)
- [ ] Each task has clear completion criteria
- [ ] Subtasks are atomic and independently completable
- [ ] File paths are accurate and specific
- [ ] Complexity estimates are provided (if enabled)

## Test Coverage
- [ ] Test tasks are included for implementation tasks (if enabled)
- [ ] Test cases cover happy path and edge cases
- [ ] Test file paths follow project conventions

## Documentation
- [ ] Task breakdown document follows template structure
- [ ] Implementation phases are clearly defined
- [ ] Dependency graph is accurate
- [ ] Story file Tasks/Subtasks section is updated

## Human Review Items
- [ ] Task ordering is logical
- [ ] Granularity is appropriate (not too coarse, not too fine)
- [ ] No missing tasks for complete AC coverage
- [ ] Dependencies are correctly identified
