---
name: vicem-context-baton-diet
description: Compact coding sessions by 80-92% using AST side-effect skeletonization ([pure]/[effects: ...]), SHA-256 .vicem/ledger.json rehydration, secret scrubbing, and .vicem/BATON.md handoffs.
---
# vicem-context-baton-diet (Rank #15 — `Rakkunn/vicem`)

- **Upstream Repository:** [Rakkunn/vicem](https://github.com/Rakkunn/vicem)
- **License:** `MIT`
- **Target Runtime:** `Zero-Dep Node CLI + Stdio MCP + SKILL.md`
- **Endpoint / Entry:** `stdio (`npx -y vicem-cli mcp`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `vicem_rehydrate(file, symbol, include_callees)` — SHA-256-checked, secret-redacted AST body lookup
- CLI: `vicem self` (rescue context rot), `vicem map`, `vicem gemini|claude|codex|web`, `vicem stats`, `vicem doctor`

## Wiring & Configuration

```bash
npx skills add RAKKUNN/vicem -g
claude mcp add vicem -- npx -y vicem-cli mcp
```

## Fleet Steps

1. Verify `SHA256SUMS` before running; zero npm dependencies and zero network calls.
2. Pair `.vicem/BATON.md` with `swarm-director-suite` / `leapfrog-twin` for compaction-proof handoffs.
3. Rely on built-in regex + Shannon-entropy secret redaction and 4-layer `BatonInjectionGuard`.

## Gotchas & Guardrails

- Use `--preview` instead of legacy `--dry-run` for zero-write previews.
