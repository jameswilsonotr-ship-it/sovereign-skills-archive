---
name: cloudflare-product-remote-mcp
description: Connect Cloudflare's product-specafic Streamable HTTP MCP servers: keyless Docs search, isolated Browser Run rendering, and ephemeral Sandbox Containers.
---
# cloudflare-product-remote-mcp (Rank #3 — `cloudflare/mcp-server-cloudflare`)

- **Upstream Repository:** [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)
- **License:** `Apache-2.0`
- **Target Runtime:** `Remote Streamable HTTP MCP`
- **Endpoint / Entry:** `https://docs.mcp.cloudflare.com/mcp`
- **Required Secret Slots:** `none (docs) / CLOUDFLARE_API_TOKEN (browser, containers)`

## Tools & Capabilities

- `https://docs.mcp.cloudflare.com/mcp` — Keyless Cloudflare documentation search
- `https://browser.mcp.cloudflare.com/mcp` — Headless edge fetch, Markdown conversion, screenshots
- `https://containers.mcp.cloudflare.com/mcp` — Ephemeral isolated sandbox containers
- `https://dex.mcp.cloudflare.com/mcp` & `https://casb.mcp.cloudflare.com/mcp` — Zero Trust DEX/CASB

## Wiring & Configuration

Register `https://docs.mcp.cloudflare.com/mcp` directly via Streamable HTTP (no token required).

## Fleet Steps

1. Attach `https://docs.mcp.cloudflare.com/mcp` immediately as a zero-secret reference endpoint.
2. Use `browser.mcp.cloudflare.com/mcp` when edge-isolated page rendering is preferred over local Playwright.
3. Break large observability/log queries into small calls to avoid context overflow.

## Gotchas & Guardrails

- Legacy `/sse` endpoints return `410 Gone`; always use `/mcp`.
- Browser Run and Containers require paid Cloudflare Workers quotas.
