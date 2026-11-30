---
name: recall-wikilink-memory-mcp
description: Share plain-Markdown [[wiki-link]] memories across agents over MCP with breadth-first token-budgeted traversal, decay_class schedules, and automatic secret redaction.
---
# recall-wikilink-memory-mcp (Rank #20 — `fainir/recall`)

- **Upstream Repository:** [fainir/recall](https://github.com/fainir/recall)
- **License:** `MIT`
- **Target Runtime:** `Zero-Dep Stdio MCP + Node Library + Gemini Extension`
- **Endpoint / Entry:** `stdio (`npx -y @fainir/recall@0.3.0 --read-only`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `memory_list`, `memory_get`, `memory_recall` (BFS `[[wiki-links]]` up to `budget_tokens`), `memory_due`
- `memory_write`, `memory_delete` (omitted under `--read-only`)

## Wiring & Configuration

```bash
gemini extensions install https://github.com/fainir/recall
npx -y @fainir/recall@0.3.0 --dir /path/to/memory --read-only
```

## Fleet Steps

1. Run `--read-only` when sharing project memory across agents; secret redaction runs automatically in `v0.3.0+`.
2. Map `decay_class` (`ephemeral` 7d, `fast` 30d, `slow` 90d, `permanent` 730d) to `autograph` / `memory.md` hygiene.

## Gotchas & Guardrails

- Do not pass `--allow-secrets` in shared agent sessions.
