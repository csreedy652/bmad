# Debugger Workflow Validation Checklist

## Pre-Execution Checks
- [ ] Validation scope is clearly defined (task or full story)
- [ ] Modified files list is accurate
- [ ] Test commands are detected or configured
- [ ] Sandbox environment is available (if enabled)

## Static Analysis
- [ ] Linting runs successfully (no command errors)
- [ ] All ERROR-level lint issues are reported
- [ ] Type checking runs successfully
- [ ] Type errors include file and line information

## Test Execution
- [ ] Correct test command is used
- [ ] Tests run in appropriate scope (modified code focus)
- [ ] Test failures include error messages and stack traces
- [ ] Flaky tests are identified vs real failures
- [ ] Similar issue search provides useful suggestions

## Sandbox Execution
- [ ] Sandbox environment initializes correctly
- [ ] All execution scenarios from AC are tested
- [ ] Output is captured correctly
- [ ] Side effects are tracked
- [ ] Execution errors include root cause analysis

## Report Quality
- [ ] Overall status accurately reflects results
- [ ] Blocking issues are clearly identified
- [ ] Suggestions are actionable
- [ ] Report is saved to correct location

## Result Communication
- [ ] Status (PASS/FAIL/PARTIAL) is clearly returned
- [ ] Blocking issues are summarized for coder
- [ ] Next steps are provided
