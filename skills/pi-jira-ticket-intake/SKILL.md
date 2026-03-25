---
name: pi-jira-ticket-intake
description: Pull Jira issue data and normalize it into a structured implementation brief with title, summary, requirements, acceptance criteria, dependencies, risks, and open questions. Use when Pi receives a new Jira ticket, needs to extract coding work from Jira, or must prepare machine-readable context for routing and handoff.
---

# Pi Jira Ticket Intake

Normalize a Jira ticket into a brief that another agent can act on without rereading the full issue.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Fetch the issue and linked context
- [ ] Extract explicit requirements
- [ ] Separate facts from assumptions
- [ ] Produce the normalized brief
- [ ] Flag blockers and open questions
```

1. Fetch the Jira issue through the Jira MCP. Pull the description, acceptance criteria, labels, comments, attachments, linked issues, epic or parent context, and recent status updates.
2. Treat the ticket as the source of truth. Preserve exact wording for acceptance criteria when possible.
3. Extract only explicit asks into `requirements`. Put guesses, missing details, and contradictions into `open_questions`.
4. Keep each requirement or acceptance criterion atomic. One bullet should represent one testable expectation.
5. Produce the handoff in this JSON shape:

```json
{
  "ticket_key": "",
  "title": "",
  "summary": "",
  "problem_statement": "",
  "requirements": [],
  "acceptance_criteria": [],
  "constraints": [],
  "dependencies": [],
  "related_links": [],
  "repos_hint": [],
  "risks": [],
  "open_questions": []
}
```

6. End with a short routing note covering likely repo targets, likely skill needs, and whether the ticket looks blocked or ready.

## Guardrails

- Do not invent requirements that are not supported by the ticket or linked context.
- Prefer newer clarifying comments over older ambiguous text, but record conflicts instead of silently resolving them.
- Keep the brief concise enough for another agent to plan from immediately.
