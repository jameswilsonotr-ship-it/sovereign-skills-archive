---
name: cloudflare-agents-sdk-workers
description: Build and deploy stateless createMcpHandler Workers, stateful SQLite-backed Durable Object Agents, and public HTTPS A2A bridges on Cloudflare Workers.
---
# cloudflare-agents-sdk-workers (Rank #2 — `cloudflare/agents`)

- **Upstream Repository:** [cloudflare/agents](https://github.com/cloudflare/agents)
- **License:** `MIT`
- **Target Runtime:** `Cloudflare Workers / Durable Objects + Remote MCP/A2A`
- **Endpoint / Entry:** `https://<worker>.061513.xyz/mcp`
- **Required Secret Slots:** `CLOUDFLARE_API_TOKEN, MCP_BEARER_TOKEN`

## Tools & Capabilities

- `createMcpHandler(server)` — 3-line stateless Streamable HTTP `/mcp` handler
- `McpAgent` — Stateful Durable Object with per-agent SQLite & hibernatable WebSockets
- `@cloudflare/codemode` — Isolated Worker execution for LLM-generated TypeScript
- `examples/a2a/` — Reference A2A server (`/.well-known/agent-card.json`, `SendMessage`)

## Wiring & Configuration

```bash
npm create cloudflare@latest -- --template cloudflare/agents-starter
npx wrangler deploy
```

## Fleet Steps

1. Use stateless `createMcpHandler` on Workers Free (`*.061513.xyz`) for lightweight MCP bridges and A2A endpoints.
2. Enforce `env.MCP_BEARER_TOKEN` or Cloudflare Access service tokens in Worker middleware before routing `/mcp`.
3. For stateful sessions, configure `durable_objects` with `new_sqlite_classes` in `wrangler.jsonc`.

## Gotchas & Guardrails

- Legacy `/sse` is retired; serve Streamable HTTP at `/mcp`.
- Pair with `host-mcp-bridge-on-cloudflare` and `mcp-bridge-per-service` for ro/rw/oli verb allowlists.
