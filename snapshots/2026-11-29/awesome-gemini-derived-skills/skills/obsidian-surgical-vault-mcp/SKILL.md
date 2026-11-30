---
name: obsidian-surgical-vault-mcp
description: Read, search (text/JSONLogic/Omnisearch BM25), and surgically patch Obsidian headings, blocks, tags, and YAML frontmatter with path-scoped read/write/deny policies.
---
# obsidian-surgical-vault-mcp (Rank #7 — `cyanheads/obsidian-mcp-server`)

- **Upstream Repository:** [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)
- **License:** `Apache-2.0`
- **Target Runtime:** `Stdio + Streamable HTTP MCP`
- **Endpoint / Entry:** `http://127.0.0.1:3010/mcp (or stdio)`
- **Required Secret Slots:** `OBSIDIAN_API_KEY, MCP_AUTH_SECRET_KEY (if HTTP)`

## Tools & Capabilities

- `obsidian_get_note`, `obsidian_list_notes`, `obsidian_list_tags`, `obsidian_search_notes`
- `obsidian_write_note`, `obsidian_append_to_note`, `obsidian_patch_note`, `obsidian_replace_in_note`
- `obsidian_manage_frontmatter`, `obsidian_manage_tags`, `obsidian_delete_note`
- Resources: `obsidian://vault/{+path}`, `obsidian://tags`, `obsidian://status`, `skill://obsidian-guide/SKILL.md`

## Wiring & Configuration

```bash
claude mcp add obsidian-mcp-server -e OBSIDIAN_API_KEY=your-api-key -- npx -y obsidian-mcp-server
```

## Fleet Steps

1. Requires Obsidian Local REST API plugin (`v4.0.0+`).
2. Enforce `OBSIDIAN_READ_ONLY=true` or `OBSIDIAN_READ_PATHS` / `OBSIDIAN_WRITE_PATHS` / `OBSIDIAN_DENY_PATHS` for dual-vault safety.
3. Enable `OBSIDIAN_DELETE_ELICITATION=true` if delete confirmation is desired; keep `OBSIDIAN_ENABLE_COMMANDS=false`.

## Gotchas & Guardrails

- Requires live Obsidian desktop app + Local REST API plugin; for headless Linux VMs, use `bitbonsai/mcpvault`.
