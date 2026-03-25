---
name: codex-git-pr-workflow
description: Handle the final git workflow for a finished change by inspecting diffs, writing a focused commit message, pushing the branch, and creating a pull request with summary and test plan. Use when Codex has completed implementation and validated the work.
---

# Codex Git PR Workflow

Finish a validated change with a clean commit history and a pull request that reviewers can act on quickly.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Review status and diff
- [ ] Stage only relevant files
- [ ] Create the focused commit
- [ ] Push the branch
- [ ] Open the PR with summary and test plan
```

1. Inspect `git status`, staged and unstaged diff, and recent commit style before composing the commit message.
2. Stage only files that belong to the ticket. Exclude secrets, local config, and unrelated edits.
3. Write a concise commit message that explains why the change exists, not just what changed.
4. Push the current branch if it already exists, or create a branch that follows team naming if needed. If no convention is known, default to `<ticket-key>-short-summary`.
5. Create the PR with this structure:

```markdown
## Summary
- ...

## Test plan
- ...

## Risks
- ...
```

6. Include the Jira ticket link, screenshots, videos, or testing proof when available.

## Guardrails

- Respect repository hooks and branch protections. Do not bypass them silently.
- Never force push unless explicitly requested.
- Do not amend history unless it is clearly safe and intentionally requested.
- Keep the PR scoped to the ticket. Split unrelated work out instead of hiding it in the description.
- If validation is incomplete, say so explicitly in the PR body.
