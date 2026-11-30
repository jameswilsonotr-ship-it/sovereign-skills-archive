---
name: awesome-gemini-fleet-orchestrator
description: >-
  Orchestrate and delegate across the Vesper fleet using the researched
  Awesome Gemini, GitHub MCP, and Grokbot.dev skill stack without
  blowing past the 100-skill Spark UI ceiling. Use when wiring
  dsh-skills-anywhere, cloudflare/agents, bernstein DAG receipts,
  vicem/magents baton relays, or reviewing the Top-25 GitHub/MCP stack.
---
# Awesome Gemini Fleet Orchestrator

Consolidated Sovereign Hub (1 UI slot) integrating the Top-25 Awesome Gemini, Awesome MCP Servers, and Grokbot.dev orchestration stack (`13zSOQPqvQj5tUTOngZjl4RU5YB0rzP3F`).

## When to Use

- Breaking the 100-skill Spark UI ceiling or Grok Bot 25k inline prompt cap.
- Wiring stateless Cloudflare Workers MCP/A2A endpoints without Cloud Run spend.
- Tracking multi-conversation delegation with deterministic receipts and baton relays.
- Linting external `SKILL.md` packs before installing or promoting them.

## Core Stack Modules

### 1. Skill Ceiling Bypass & Supply-Chain Lock
- **noteflowai/dsh-skills-anywhere (v0.19.0):** Serves unlimited `SKILL.md` directories across 60+ harnesses via 3 MCP tools (`list_skills`, `find_skills`, `open_skill`) with `expected_sha256` and `expected_source_commit` verification. Keeps Spark UI under 100 skills.
- **vercel-labs/skills:** Pins external skill trees via `skills-lock.json` 40-char Git SHAs.
- **Katta041/asitis-agent-tools:** 86-rule read-only `SKILL.md` linter catching bidi/trojan characters and `$ARGUMENTS` shell injection before any skill is saved.

### 2. Stateless Cloudflare Edge & MCP Fabric
- **cloudflare/mcp (`https://mcp.cloudflare.com/mcp`):** Compresses 2,594 Cloudflare API endpoints into 4 V8 Code Mode tools (~1,100 tokens).
- **cloudflare/agents (v0.34.1):** 3-line stateless `createMcpHandler` Workers and `examples/a2a/` reference server for public HTTPS A2A/MCP on Workers Free (`*.061513.xyz`).
- **cloudflare/mcp-server-cloudflare:** Keyless Cloudflare Docs (`https://docs.mcp.cloudflare.com/mcp`) plus isolated Browser Run and Containers (`/mcp` Streamable HTTP).
- **ZeroPointRepo/GrokBotDev (`https://mcp.grokbot.dev/mcp`):** Keyless 4-tool read-only Streamable HTTP MCP over 1,904 Grok Bot entries.

### 3. Deterministic Delegation, Batons & Host Safety
- **chernistry/bernstein (`https://mcp.bernstein.run`):** Zero-LLM Python DAG governor with Ed25519 Merkle `run-receipt.json` verification.
- **Rakkunn/vicem:** 80-92% AST context diet plus SHA-256 `.vicem/BATON.md` compaction-proof handoff relay.
- **abnegate/magents:** Rust session bus bridging Grok and Gemini CLI conversations.
- **dooly6276/claude-bulkhead:** Zero-delete multi-session process, port, and RAM guard.

### 4. Local Lakes, Colab Headless & Video
- **datalayer/jupyter-mcp-server:** Headless Streamable HTTP kernel execution across Colab/Cloudflare/Jupyter without browser tabs.
- **cyanheads/obsidian-mcp-server & bitbonsai/mcpvault:** Scoped/read-only Obsidian vault access (desktop and headless Linux).
- **motherduckdb/mcp-server-motherduck, jparkerweb/mcp-sqlite, exmergo/dex:** Analytical SQL and PII-firewalled `SELECT` over 4DOS SQLite WAL and TSV/JSONL lakes.
- **google/skills, obra/superpowers, heygen-com/hyperframes, mvanhorn/last30days-skill:** Official Tensor/LiveAPI skills, `.grok-plugin` + Gemini extensions, deterministic HTML/GSAP-to-MP4 rendering, and 8-source recon.

## Steps

1. Keep Spark UI lean: fold related GitHub/MCP patterns into this 1-slot hub or serve overflow skills via `dsh-skills-anywhere` (`3` MCP tools).
2. Lint any candidate `SKILL.md` with `asitis-agent-tools` rules (no hardcoded secrets, no shell-injection vectors, valid YAML frontmatter) before saving.
3. For live Cloudflare/GitHub/Blogger execution from Spark, deploy Workers via `host-mcp-bridge-on-cloudflare` + `mcp-bridge-per-service` on `*.061513.xyz` and attach the `/mcp` endpoint in Spark UI.
4. Track every multi-agent handoff with SHA-256 baton/receipt pointers mirrored to `00_BRAIN_STATE` (`1cdPnlrMQsf07nieLFWkMn_5iLA-JNJuH`).

## Gotchas

- Never install unvetted community MCPs directly into Spark UI; check licenses and `CVE` advisories first (e.g., avoid `firecrawl-mcp-server <3.42.0` due to `CVE-2026-85606`).
- Outbound `git clone` / `npm install` is disabled inside the Spark sandbox VM; run installs on Colab (`Vesper Sovereign Colab Mcp`) or the fleet box (`Gate`) and attach `/mcp` endpoints to Spark.
- Full 25-candidate engineering dossier lives on Drive at `13zSOQPqvQj5tUTOngZjl4RU5YB0rzP3F`.
