---
name: duckdb-motherduck-lake-mcp
description: Run fast read-only analytical SQL across local .duckdb, .sqlite, .parquet, .csv, and .jsonl lakes using non-locking ephemeral DuckDB connections.
---
# duckdb-motherduck-lake-mcp (Rank #9 — `motherduckdb/mcp-server-motherduck`)

- **Upstream Repository:** [motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck)
- **License:** `MIT`
- **Target Runtime:** `Stdio + Streamable HTTP MCP`
- **Endpoint / Entry:** `http://localhost:8000/mcp (or stdio `uvx mcp-server-motherduck`)`
- **Required Secret Slots:** `none (local) / MOTHERDUCK_TOKEN (md: cloud)`

## Tools & Capabilities

- `execute_query` — Execute DuckDB SQL dialect queries
- `list_databases`, `list_tables`, `list_columns` — Inspect schemas
- `switch_database_connection` — Switch DBs (requires `--allow-switch-databases`)

## Wiring & Configuration

```bash
gemini mcp add -s user duckdb uvx mcp-server-motherduck --db-path :memory:
```

## Fleet Steps

1. Default to read-only mode with `--ephemeral-connections True` so 4DOS SQLite WAL catalogs never lock.
2. Keep `--max-rows 1024` and `--max-chars 50000` to protect LLM context windows.

## Gotchas & Guardrails

- For untrusted multi-tenant exposure, local read-only mode still reads local filesystem paths; use `--init-sql` or MotherDuck SaaS mode.
