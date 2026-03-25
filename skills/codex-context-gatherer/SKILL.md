---
name: codex-context-gatherer
description: Collect the files, symbols, existing patterns, tests, and documentation most relevant to a ticket across the repo and external knowledge sources such as Confluence. Use when Codex needs to understand an unfamiliar area before planning or implementation.
---

# Codex Context Gatherer

Find the smallest high-signal set of code and documentation needed to plan or implement the ticket safely.

## Gathering Workflow

Copy this checklist and update it as work progresses:

```text
Task Progress:
- [ ] Extract ticket nouns and likely symbols
- [ ] Search for existing implementations
- [ ] Read nearby tests and docs
- [ ] Pull external docs only if needed
- [ ] Summarize the findings
```

1. Start from the ticket language: feature names, endpoints, models, components, tables, flags, and user flows.
2. Search for exact symbols first, then analogous patterns. Prefer existing implementations over greenfield design.
3. Read only the highest-signal files: current implementation, adjacent tests, configuration, and docs that explain behavior.
4. Pull Confluence or other external docs only when repo context is incomplete or the ticket explicitly points there.
5. Produce a structured brief in this format:

```markdown
## Relevant files
- `path`: why it matters

## Existing patterns
- pattern or symbol: where it appears

## Tests to mirror
- `path`: what to copy or extend

## External docs
- title or link: why it matters

## Unknowns
- ...
```

## Guardrails

- Distinguish observed facts from assumptions.
- Cite exact file paths, symbol names, and document titles whenever possible.
- Stop once another skill can answer what to change, where to change it, and how to verify it.
- Favor breadth first, then deepen only on the most relevant paths.
