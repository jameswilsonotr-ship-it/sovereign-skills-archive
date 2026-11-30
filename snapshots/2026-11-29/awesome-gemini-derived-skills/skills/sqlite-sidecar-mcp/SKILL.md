---
name: sqlite-sidecar-mcp
description: Inspect schemas and run parameterized SQLite queries and CRUD operations (with v1.0.9 CWE-89 SQL-injection remediation) over local .sqlite/.db sidecars.
---
# sqlite-sidecar-mcp (Rank #10 — `jparkerweb/mcp-sqlite`)

- **Upstream Repository:** [jparkerweb/mcp-sqlite](https://github.com/jparkerweb/mcp-sqlite)
- **License:** `MIT`
- **Target Runtime:** `Stdio MCP`
- **Endpoint / Entry:** `stdio (`npx -y mcp-sqlite`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- Introspection: `db_info`, `list_tables`, `get_table_schema`
- Query/CRUD: `query` (parameterized `?` values), `create_record`, `read_records`, `update_records`, `delete_records`

## Wiring & Configuration

```json
{
  "mcpServers": {
    "MCP SQLite Server": {
      "command": "npx",
      "args": ["-y", "mcp-sqlite", "<path-to-your-sqlite-database.db>"]
    }
  }
}
```

## Fleet Steps

1. Replaces the archived official SQLite reference server.
2. Point at read-only snapshot copies (`chmod 0444`) of 4DOS / conversation-lake SQLite WAL databases.

## Gotchas & Guardrails

- Pin `mcp-sqlite@1.0.9+` to ensure CWE-89 SQL-injection patches are active.
