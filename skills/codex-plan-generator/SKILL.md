---
name: codex-plan-generator
description: Turn ticket context and gathered codebase knowledge into a concrete implementation plan with steps, risks, likely touchpoints, and validation strategy. Use when Codex has enough context to reason about the solution but should plan before editing code.
---

# Codex Plan Generator

Turn ticket context into an implementation plan another skill can execute with minimal ambiguity.

## Planning Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Restate the goal and constraints
- [ ] Identify likely touchpoints
- [ ] Break the work into ordered steps
- [ ] Define validation
- [ ] Record risks and open questions
```

1. Restate the goal, the acceptance criteria, and any hard constraints from the ticket or repo context.
2. Identify the most likely files, components, services, or data models that will change.
3. Break the work into ordered steps. Keep each step small enough to validate.
4. Add a validation strategy that makes it obvious how success will be proven.
5. Record risks, migration or rollback concerns, and any open questions that could block implementation.
6. Produce the plan in this format:

```markdown
# Plan

## Goal

## Constraints
- ...

## Likely touchpoints
- ...

## Proposed changes
1. ...
2. ...

## Validation
- ...

## Risks
- ...

## Open questions
- ...
```

## Guardrails

- Do not start editing code in this skill; produce the plan first.
- Prefer the smallest design that satisfies the ticket and acceptance criteria.
- Separate required work from nice-to-have cleanup.
- If uncertainty is high, make discovery or validation the first plan step.
