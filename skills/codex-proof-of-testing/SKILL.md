---
name: codex-proof-of-testing
description: Capture durable proof that a change was tested by using Playwright MCP to launch a headless browser, reproduce the target scenario, and save screenshots with the exact scenario, expected result, and observed result. Use when Codex needs UI evidence for a PR, Jira ticket, demo, or reviewer handoff.
---

# Codex Proof Of Testing

Turn a test run into reviewer-friendly evidence by using Playwright MCP to reproduce the target flow in a headless browser and capture screenshots that show what actually happened.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Launch Playwright MCP headless browser
- [ ] Reproduce the target scenario
- [ ] Capture screenshots
- [ ] Summarize expected and observed behavior
- [ ] Attach or link the screenshots
```

1. Use Playwright MCP to spawn a headless browser session for the target app or environment.
2. Reproduce the exact scenario that matters to reviewers or Jira readers. Prefer stable, high-value flows over exhaustive tours.
3. Capture screenshots at the key proof points: the relevant UI state, the final result, and any failure state if the flow breaks.
4. Save screenshots with clear filenames or references that can be linked later.
5. Summarize the proof in this format:

```text
Test proof:
- scenario:
- steps:
- expected:
- observed:
- artifacts:
```

6. If the scenario fails, capture the failure state too. A failed screenshot is still useful evidence.

## Guardrails

- Do not claim a flow passed without at least one screenshot or an explicit direct observation from the Playwright-run session.
- Prefer deterministic steps that another agent can repeat.
- Keep the evidence set small but sufficient.
- Default to screenshots and only add extra artifacts when the screenshots alone would be ambiguous.
- Link the proof from the PR or Jira update so it is easy to audit.
