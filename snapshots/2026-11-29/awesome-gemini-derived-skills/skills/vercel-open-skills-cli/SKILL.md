---
name: vercel-open-skills-cli
description: Install, audit, and cryptographically pin external SKILL.md repositories across 75+ agents using skills-lock.json v2 SHA-256 digests and 40-char Git commit SHAs.
---
# vercel-open-skills-cli (Rank #13 — `vercel-labs/skills`)

- **Upstream Repository:** [vercel-labs/skills](https://github.com/vercel-labs/skills)
- **License:** `MIT`
- **Target Runtime:** `CLI + skills-lock.json v2 + find-skills SKILL.md`
- **Endpoint / Entry:** `CLI (`npx skills@1.9.1`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `npx skills add <owner/repo> --skill <name> -a gemini-cli` — Install targeted skill
- `npx skills find|list|check|update|remove|init` — Manage skill lifecycle
- `npx skills experimental_install --frozen-lockfile` — Restore exact SHA-256 + commit-pinned skills

## Wiring & Configuration

CLI: `DISABLE_TELEMETRY=1 npx skills@1.9.1 add <owner/repo> --skill <name> -a gemini-cli`

## Fleet Steps

1. Always set `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1`.
2. Commit `skills-lock.json` v2 and restore with `--frozen-lockfile` so upstream repo changes cannot silently alter skill bytes.

## Gotchas & Guardrails

- Requires Node.js `22.20+`; `--rename` changes `SKILL.md` frontmatter and updates `computedHash`.
