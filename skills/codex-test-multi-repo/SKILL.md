---
name: codex-test-multi-repo
description: Validate cross-repository changes by coordinating setup, running per-repo checks, starting affected services, and exercising the integrated flow in a browser when needed. Use when a ticket spans multiple repos or changes an interface between services.
---

# Codex Test Multi Repo

Verify that a cross-repo change works both inside each repo and across the live integration boundaries between them.

## Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Identify repo roles and dependencies
- [ ] Run per-repo checks
- [ ] Start the minimum viable integration environment
- [ ] Exercise the integrated flow
- [ ] Capture evidence and summarize gaps
```

1. List each repo and its role: producer, consumer, frontend, backend, shared library, or infrastructure.
2. Run the smallest meaningful validation inside each repo before starting the integrated test.
3. Start only the services required for the scenario under test. Reuse existing dev scripts or compose files when available.
4. Verify the contract boundary explicitly: API shape, shared types, schema changes, events, environment variables, auth flows, or deployment wiring.
5. Exercise the end-to-end path through browser automation or direct API calls, depending on where the user-visible risk lives.
6. Produce one combined report with per-repo status, integrated result, artifact paths, and remaining gaps.

## Guardrails

- Test the interface between repos, not just the internals of each repo.
- Keep environment notes explicit so another agent can reproduce the setup.
- Capture screenshots or video for browser-visible flows.
- If a dependency cannot run locally, validate as far as possible and state exactly what remains unverified.
