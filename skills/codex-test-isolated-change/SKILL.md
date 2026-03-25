---
name: codex-test-isolated-change
description: Choose and run the smallest useful validation for in-progress changes, such as targeted unit tests, focused integration tests, type checks, or a narrow browser flow. Use while Codex is editing code and needs fast feedback without running the full repo suite.
---

# Codex Test Isolated Change

Use fast, local feedback loops while editing so broken changes are caught early without paying the cost of the full repo suite.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Identify the change surface
- [ ] Pick the smallest useful validation
- [ ] Run the check
- [ ] Fix failures or gaps
- [ ] Record the result
```

1. Identify the change surface first: logic, API, data model, UI, configuration, or build tooling.
2. Prefer the nearest existing validation:
   - a single unit test file or test name
   - a module-level integration test
   - a focused typecheck or lint command
   - a narrow browser flow for UI work
3. Escalate to broader checks only when focused validation is missing or the change crosses boundaries.
4. Record the exact command, result, and any gaps in coverage.
5. Re-run the same focused validation after each meaningful edit until it passes.

## Guardrails

- Optimize for fast feedback, not maximum coverage.
- Do not hide failures. Capture the failing command and fix the issue or note the gap.
- Avoid the whole-repo suite unless the isolated checks are insufficient.
- If no targeted test exists, run the smallest build, lint, or smoke check available and call out the missing test coverage.
