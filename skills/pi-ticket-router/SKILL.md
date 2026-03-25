---
name: pi-ticket-router
description: Determine which repositories, systems, skills, and tools are required for a ticket and produce a Codex handoff with scope, repo map, execution order, and unknowns. Use when Pi has a normalized ticket brief and must decide where work should happen before invoking Codex.
---

# Pi Ticket Router

Turn a normalized ticket brief into an execution handoff that tells Codex what to touch, what to ignore, and what to ask next.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Review the normalized brief
- [ ] Identify affected systems and repos
- [ ] Select skills and MCP tools
- [ ] Choose execution mode
- [ ] Produce the Codex handoff
```

1. Start from the normalized ticket brief, not the raw Jira prose.
2. Identify the domains involved: frontend, backend, data, infrastructure, mobile, docs, or shared libraries.
3. Map those domains to the minimum repo set needed to ship the ticket. Prefer a smaller repo list over speculative routing.
4. Select the skills and MCP tools required to finish the work. Include only tools that materially change execution.
5. Choose one execution mode:
   - `single-repo`
   - `multi-repo-sequential`
   - `multi-repo-coordinated`
6. Produce the handoff in this JSON shape:

```json
{
  "ticket_key": "",
  "execution_mode": "",
  "repos": [
    {
      "name": "",
      "priority": "primary",
      "why": "",
      "expected_changes": []
    }
  ],
  "skills": [],
  "mcps": [],
  "blocking_unknowns": [],
  "codex_handoff": {
    "goal": "",
    "constraints": [],
    "success_criteria": [],
    "first_actions": []
  }
}
```

## Routing Rules

- Use exact skill identifiers in `skills` so Codex can invoke them directly.
- Add downstream repos when the ticket changes a shared API, event contract, schema, or shared package.
- Keep non-coding follow-ups out of the repo list. Put them in `blocking_unknowns` or the handoff constraints.
- If repo ownership is ambiguous, include the best candidate repo and note the uncertainty explicitly.
- Stop routing once another agent can answer which repo comes first, which tools come next, and what success looks like.
