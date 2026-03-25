---
name: pi-jira-sync-updater
description: Post concise progress updates back to Jira, transition ticket status when appropriate, and add pull request links plus testing evidence. Use when Pi needs to keep Jira in sync with planning, coding, blockers, review, or completion.
---

# Pi Jira Sync Updater

Keep Jira aligned with the real state of work without spamming the issue or hiding blockers.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Read the current Jira state
- [ ] Detect the material state change
- [ ] Prepare the smallest useful update
- [ ] Post status, blockers, or PR links
- [ ] Confirm Jira now reflects reality
```

1. Read the current status, assignee, latest automation comments, and existing PR links before posting anything.
2. Post only when there is a material change: work started, blocked, plan ready, PR opened, review requested, merged, or done.
3. Use concise updates in this shape:

```markdown
Status: <in progress | blocked | in review | done>
Summary: <one or two sentences>
Next: <next action or reviewer ask>
Links: <PR, build, screenshots, videos, or test proof>
```

4. Prefer updating the most recent automation thread or adding one canonical follow-up comment instead of posting multiple near-duplicate comments.
5. When a PR exists, include the PR URL and a one-line summary of what changed and how it was tested.
6. When blocked, state the blocker, the owner, and the exact missing input needed to unblock.
7. When complete, make sure Jira contains the final PR or merge link and the final testing evidence.

## Guardrails

- Never overwrite or paraphrase human comments as if they were written by the automation.
- Use team-specific workflow states when they exist; otherwise choose the closest equivalent and be explicit in the comment.
- Link durable artifacts when possible: PR URL, screenshots, videos, test runs, or deployment preview.
- Avoid repetitive updates that add no new information.
