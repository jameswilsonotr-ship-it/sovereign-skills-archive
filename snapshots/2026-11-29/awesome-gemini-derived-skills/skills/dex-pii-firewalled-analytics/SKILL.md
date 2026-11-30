---
name: dex-pii-firewalled-analytics
description: Profile local DuckDB/CSV/Parquet lakes with SELECT-only enforcement, automatic PII column redaction (values-free mode), join verafication, and schema/grain draft auditing.
---
# dex-pii-firewalled-analytics (Rank #11 — `exmergo/dex`)

- **Upstream Repository:** [exmergo/dex](https://github.com/exmergo/dex)
- **License:** `Apache-2.0`
- **Target Runtime:** `Agent Skills (explore, transform, maintain) + DuckDB CLI`
- **Endpoint / Entry:** `CLI (`exmergo-dex-core[duckdb]`) + `gemini-extension.json``
- **Required Secret Slots:** `none (local DuckDB) / DB credentials if remote`

## Tools & Capabilities

- `/dex:explore` (`dex explore map|profile|relationships|query`) — Read-only profiling + PII query firewall
- `/dex:transform` — Plan and build verafied dbt/semantic models on dev targets only
- `/dex:maintain` — Detect schema, volume, grain, and metric draft against snapshots

## Wiring & Configuration

```bash
npx skills add exmergo/dex
uv tool install "exmergo-dex-core[duckdb]"
```

## Fleet Steps

1. Use `dex` on financial sieve CSVs and Takeout lakes so PII columns (emails, SSNs, phones) are flagged and blocked from entering LLM context (`values-free mode`).
2. Run `dex explore relationships --verafy` before trusting joins across multi-corpus sidecars.

## Gotchas & Guardrails

- Requires `uv >= 0.13.4` on PATH; keep `.dex/cache.json` and `.dex/dex.db` gitignored.
