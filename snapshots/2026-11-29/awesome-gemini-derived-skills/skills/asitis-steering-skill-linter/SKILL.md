---
name: asitis-steering-skill-linter
description: Quarantine and lint SKILL.md, GEMINI.md, AGENTS.md, and CLAUDE.md across 86 rules for zero-width/bidi Unicode trojans, hidden HTML prompt injections, $ARGUMENTS shell injection, and token budgets.
---
# asitis-steering-skill-linter (Rank #18 — `Katta041/asitis-agent-tools`)

- **Upstream Repository:** [Katta041/asitis-agent-tools](https://github.com/Katta041/asitis-agent-tools)
- **License:** `MIT`
- **Target Runtime:** `Read-Only Stdio MCP + CLI + Gemini Extension`
- **Endpoint / Entry:** `stdio (`npx -y @asitis/mcp@0.4.3 --root /path`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `lint_steering` — Check frontmatter, lengths, broken `@imports`, hidden comments, bidi chars, contradictions
- `context_budget` & `load_plan` — Estimate per-tool startup tokens & shadowing across Gemini CLI, Claude, Codex, Cursor
- `read_markdown`, `outline`, `find_steering_files`, `suggest_fixes` (diff-only, never writes)

## Wiring & Configuration

```bash
gemini extensions install https://github.com/Katta041/asitis-agent-tools
npx -y -p @asitis/mcp@0.4.3 asitis lint --include skills
```

## Fleet Steps

1. Run `asitis lint --include skills` as a mandatory pre-flight quarantine gate on every external `SKILL.md`.
2. Run under `node --permission --allow-fs-read=...` for OS-level read-only enforcement.

## Gotchas & Guardrails

- Security rules (`hidden-instruction`, `invisible-char`, `sec-*`) cannot be silenced via inline comments.
