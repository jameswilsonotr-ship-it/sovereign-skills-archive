# Awesome-Gemini Derived Skills Index (25/25)

| # | Derived Skill Slug | Upstream Repo | License | Runtime | Secret Slot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| #1 | `cloudflare-api-codemode-mcp` | [cloudflare/mcp](https://github.com/cloudflare/mcp) | `Apache-2.0` | `Remote Streamable HTTP MCP` | `CLOUDFLARE_API_TOKEN (or OAuth 2.1)` |
| #2 | `cloudflare-agents-sdk-workers` | [cloudflare/agents](https://github.com/cloudflare/agents) | `MIT` | `Cloudflare Workers / Durable Objects + Remote MCP/A2A` | `CLOUDFLARE_API_TOKEN, MCP_BEARER_TOKEN` |
| #3 | `cloudflare-product-remote-mcp` | [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) | `Apache-2.0` | `Remote Streamable HTTP MCP` | `none (docs) / CLOUDFLARE_API_TOKEN (browser, containers)` |
| #4 | `grokbot-dev-directory-mcp` | [ZeroPointRepo/GrokBotDev](https://github.com/ZeroPointRepo/GrokBotDev) | `MIT / CC-BY-4.0` | `Remote Streamable HTTP MCP (Hosted Only)` | `none` |
| #5 | `google-official-agent-skills` | [google/skills](https://github.com/google/skills) | `Apache-2.0` | `SKILL.md Playbooks + Gemini/Claude/Codex Plugins` | `none` |
| #6 | `jupyter-gpu-sandbox-mcp` | [datalayer/jupyter-mcp-server](https://github.com/datalayer/jupyter-mcp-server) | `BSD-3-Clause` | `Remote Streamable HTTP + Stdio MCP` | `JUPYTER_TOKEN (or CODE_SANDBOX_PROXY_TOKEN)` |
| #7 | `obsidian-surgical-vault-mcp` | [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server) | `Apache-2.0` | `Stdio + Streamable HTTP MCP` | `OBSIDIAN_API_KEY, MCP_AUTH_SECRET_KEY (if HTTP)` |
| #8 | `mcpvault-daemonless-obsidian` | [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) | `MIT` | `Stdio MCP (Zero Obsidian App Required)` | `none` |
| #9 | `duckdb-motherduck-lake-mcp` | [motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck) | `MIT` | `Stdio + Streamable HTTP MCP` | `none (local) / MOTHERDUCK_TOKEN (md: cloud)` |
| #10 | `sqlite-sidecar-mcp` | [jparkerweb/mcp-sqlite](https://github.com/jparkerweb/mcp-sqlite) | `MIT` | `Stdio MCP` | `none` |
| #11 | `dex-pii-firewalled-analytics` | [exmergo/dex](https://github.com/exmergo/dex) | `Apache-2.0` | `Agent Skills (explore, transform, maintain) + DuckDB CLI` | `none (local DuckDB) / DB credentials if remote` |
| #12 | `dsh-skills-anywhere-router` | [noteflowai/dsh-skills-anywhere](https://github.com/noteflowai/dsh-skills-anywhere) | `MIT` | `Stdio MCP Server + CLI + GitHub Action` | `none (optional GITHUB_TOKEN for private repos)` |
| #13 | `vercel-open-skills-cli` | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `MIT` | `CLI + skills-lock.json v2 + find-skills SKILL.md` | `none` |
| #14 | `magents-cross-agent-bus` | [abnegate/magents](https://github.com/abnegate/magents) | `MIT` | `Rust CLI + Stdio MCP + Gemini Extension` | `none` |
| #15 | `vicem-context-baton-diet` | [Rakkunn/vicem](https://github.com/Rakkunn/vicem) | `MIT` | `Zero-Dep Node CLI + Stdio MCP + SKILL.md` | `none` |
| #16 | `bernstein-policy-governor` | [chernistry/bernstein](https://github.com/chernistry/bernstein) | `Apache-2.0` | `Python 3.12+ DAG Governor + Stdio/Remote MCP` | `none (local / mcp.bernstein.run) / BERNSTEIN_AUTH_TOKEN (remote daemon)` |
| #17 | `ponder-coverage-deliberation` | [Quinnod345/ponder](https://github.com/Quinnod345/ponder) | `MIT` | `Zero-Dep Node CLI + .grok-plugin + Gemini Extension + SKILL.md` | `none (keep PONDER_OCA=off default)` |
| #18 | `asitis-steering-skill-linter` | [Katta041/asitis-agent-tools](https://github.com/Katta041/asitis-agent-tools) | `MIT` | `Read-Only Stdio MCP + CLI + Gemini Extension` | `none` |
| #19 | `bulkhead-multi-agent-guard` | [dooly6276/claude-bulkhead](https://github.com/dooly6276/claude-bulkhead) | `MIT` | `Zero-Dep PreToolUse Hooks + CLI + Gemini Extension` | `none` |
| #20 | `recall-wikilink-memory-mcp` | [fainir/recall](https://github.com/fainir/recall) | `MIT` | `Zero-Dep Stdio MCP + Node Library + Gemini Extension` | `none` |
| #21 | `superpowers-tdd-spec-workflow` | [obra/superpowers](https://github.com/obra/superpowers) | `MIT` | `Composable SKILL.md Suite + @xai-official Grok Plugin + Gemini Extension` | `none` |
| #22 | `agentic-awesome-skills-catalog` | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | `MIT / CC-BY-4.0` | `3,151+ SKILL.md Catalog + AAS Core (`skills_index.json`)` | `none` |
| #23 | `chisle-token-mcp-compressor` | [JayPokale/Chisle](https://github.com/JayPokale/Chisle) | `MIT` | `Zero-Dep CLI + Stdio MCP Wrapper + SKILL.md` | `none` |
| #24 | `last30days-live-signal-recon` | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | `MIT` | `SKILL.md + .grok-plugin + Gemini Extension + Rust Core` | `none (core 8+ sources) / optional SCRAPECREATORS_API_KEY` |
| #25 | `hyperframes-html-to-mp4` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `Apache-2.0` | `9 SKILL.md Skills + Gemini Extension + Local/Colab FFmpeg CLI` | `none (local/Colab CLI)` |
