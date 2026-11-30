---
name: agentic-awesome-skills-catalog
description: Query and selectively stage from 3,151+ community SKILL.md playbooks using skills_index.json, compose_stack dry-run plans, and pinned Git tags.
---
# agentic-awesome-skills-catalog (Rank #22 — `sickn33/agentic-awesome-skills`)

- **Upstream Repository:** [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- **License:** `MIT / CC-BY-4.0`
- **Target Runtime:** `3,151+ SKILL.md Catalog + AAS Core (`skills_index.json`)`
- **Endpoint / Entry:** `https://github.com/sickn33/agentic-awesome-skills`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `skills_index.json` v1 — Machine-readable discovery manifest
- `aas stack validate|plan` (`compose_stack`) — Validate up to 128 skills and emit immutable preview
- `gh skill preview sickn33/agentic-awesome-skills skills/<slug>/SKILL.md@v21.4.0`

## Wiring & Configuration

```bash
gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v21.4.0
```

## Fleet Steps

1. Pull directly from pinned Git tags on GitHub (npm publishing is paused in v21.x).
2. Lint every candidate with `asitis-agent-tools` and serve approved subsets through `dsh-skills-anywhere`.

## Gotchas & Guardrails

- Never install all 3,151 skills into active context; use `dsh-skills-anywhere` or selective bundles.
