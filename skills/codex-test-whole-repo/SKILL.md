---
name: codex-test-whole-repo
description: Run the repository's final validation pass across lint, format checks, build, type checks, tests, and end-to-end coverage, plus screenshots or video when UI changes need evidence. Use when a change is ready for final verification before commit or PR.
---

# Codex Test Whole Repo

Run the repo's canonical validation flow and capture the evidence needed to prove the change is ready.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Discover canonical repo commands
- [ ] Run static checks
- [ ] Run build and automated tests
- [ ] Run end-to-end coverage
- [ ] Capture artifacts and summarize results
```

1. Discover the repo's official validation commands from package scripts, Makefiles, task runners, CI config, or project docs. Prefer those commands over invented substitutes.
2. Run the final validation in this order unless the repo defines a better order:
   - format check or lint
   - typecheck or project check
   - build
   - unit and integration tests
   - end-to-end tests
3. If the change affects a visible user flow, capture screenshots or video of the critical path in addition to automated results.
4. Produce a final validation report in this format:

```text
Validation report:
- format/lint:
- typecheck/check:
- build:
- tests:
- e2e:
- artifacts:
- gaps:
```

## Guardrails

- Prefer check mode for formatting at this stage unless the team's standard flow formats automatically.
- Save artifact paths so they can be linked in the PR or Jira ticket.
- If a validation step does not exist, state that explicitly instead of skipping it silently.
- Stop and surface failures with the exact failing command and the shortest useful diagnosis.
