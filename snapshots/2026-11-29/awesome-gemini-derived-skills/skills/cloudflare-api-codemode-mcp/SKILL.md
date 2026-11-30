---
name: cloudflare-api-codemode-mcp
description: Operate the entire 2,594-endpoint Cloudflare API in ~1,100 tokens using Cloudflare's official Code Mode Streamable HTTP MCP (docs, search, execute, whoami) and dynamic skill:// resources.
---
# cloudflare-api-codemode-mcp (Rank #1 — `cloudflare/mcp`)

- **Upstream Repository:** [cloudflare/mcp](https://github.com/cloudflare/mcp)
- **License:** `Apache-2.0`
- **Target Runtime:** `Remote Streamable HTTP MCP`
- **Endpoint / Entry:** `https://mcp.cloudflare.com/mcp`
- **Required Secret Slots:** `CLOUDFLARE_API_TOKEN (or OAuth 2.1)`

## Tools & Capabilities

- `docs` — Search Cloudflare developer documentation
- `search` — Write JS to query `spec.paths` against `openapi.forge.json`
- `execute` — Write JS calling `cloudflare.request()` in isolated Dynamic Worker Loader
- `whoami` — Return authenticated `{ id, email }` or `{ id, name }`

## Wiring & Configuration

```json
{
  "mcpServers": {
    "cloudflare-api": {
      "type": "http",
      "url": "https://mcp.cloudflare.com/mcp"
    }
  }
}
```
CLI: `gemini mcp add --transport http cloudflare-api https://mcp.cloudflare.com/mcp`

## Fleet Steps

1. Connect to `https://mcp.cloudflare.com/mcp` via OAuth 2.1 or `Authorization: Bearer $CLOUDFLARE_API_TOKEN` (account tokens need `Account Resources: Read`; avoid IP-filtered tokens).
2. Keep Code Mode enabled (`~1,100` tokens vs `244k–1.17M` raw schemas); only append `?codemode=false` when composing inside another code-mode runner.
3. Use `search({ code })` first to discover exact REST paths or GraphQL `/client/v4/graphql` queries, then `execute({ code, account_id })`.
4. Use `truncate: false` only when piping output to files rather than LLM context.

## Gotchas & Guardrails

- Never print `CLOUDFLARE_API_TOKEN` values; reference `BUNNY_ONLY_SECRETS` slot names only.
- Start with read-only scopes before granting Workers/DNS write permissions.
