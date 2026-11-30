---
name: bernstein-policy-governor
description: Orchestrate parallel CLI agents via deterministic zero-LLM Python YAML DAGs, isolated git worktrees, artifact contracts, and Ed25519-signed run-receipt.json Merkle proofs.
---
# bernstein-policy-governor (Rank #16 — `chernistry/bernstein`)

- **Upstream Repository:** [chernistry/bernstein](https://github.com/chernistry/bernstein)
- **License:** `Apache-2.0`
- **Target Runtime:** `Python 3.12+ DAG Governor + Stdio/Remote MCP`
- **Endpoint / Entry:** `https://mcp.bernstein.run (read-only receipt verifier)`
- **Required Secret Slots:** `none (local / mcp.bernstein.run) / BERNSTEIN_AUTH_TOKEN (remote daemon)`

## Tools & Capabilities

- `bernstein workflow run|resume` — Deterministic YAML DAG execution with checkpointing
- `bernstein verify receipt .sdd/runs/<id>/run-receipt.json --public-key <pub>` — Offline Ed25519 + Merkle verification
- `https://mcp.bernstein.run` — Keyless hosted MCP receipt verifier
- 55 CLI adapters including `gemini`, `agy`, `claude`, `codex`, `aider`

## Wiring & Configuration

```bash
uv tool install bernstein==4.0.2
bernstein demo
```

## Fleet Steps

1. Set `internal_llm_provider: none` in `bernstein.yaml` for purely deterministic Python scheduling.
2. Enable `BERNSTEIN_AUDIT=1` to write HMAC-chained + Ed25519-signed receipts compatible with Fleet Receipt Schema v2.4.

## Gotchas & Guardrails

- Pin exact version (`4.0.2`); `bernstein run` refuses merge-capable runs from the default branch.
