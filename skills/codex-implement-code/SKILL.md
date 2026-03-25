---
name: codex-implement-code
description: Implement an approved plan by making focused code changes that follow repository conventions, reuse existing patterns, add or update tests, and validate incrementally. Use when Codex is ready to edit code after planning and context gathering.
---

# Codex Implement Code

Execute the plan with small, deliberate edits that fit the repo instead of fighting it.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Reconfirm scope and acceptance criteria
- [ ] Edit the smallest viable set of files
- [ ] Validate incrementally
- [ ] Add or update tests
- [ ] Leave the diff ready for final cleanup and PR
```

1. Re-read the approved plan, ticket requirements, and gathered context before editing.
2. Start with the smallest change that proves the approach. Expand only after the first slice works.
3. Reuse existing project patterns, helpers, libraries, and naming conventions before introducing new abstractions or dependencies.
4. Validate incrementally after meaningful edits. Prefer fast local checks while building the change.
5. Update or add tests close to the behavior being changed.
6. Keep a short running note of assumptions, follow-ups, and blockers so another skill can finish the handoff if needed.

## Guardrails

- Keep the implementation aligned with the ticket and plan. Do not widen scope without a clear reason.
- Prefer explicit, readable code over clever indirection.
- Avoid unrelated refactors unless local cleanup is required to land the change cleanly.
- Stop and surface blockers instead of guessing on missing requirements or broken environment setup.
