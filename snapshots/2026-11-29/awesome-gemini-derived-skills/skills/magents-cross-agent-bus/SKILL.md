---
name: magents-cross-agent-bus
description: Bridge live and historical on-disk transcripts across Grok CLI, Gemini CLI, Claude Code, Codex, Cursor, and AGY via an 18-tool Rust MCP session bus.
---
# magents-cross-agent-bus (Rank #14 — `abnegate/magents`)

- **Upstream Repository:** [abnegate/magents](https://github.com/abnegate/magents)
- **License:** `MIT`
- **Target Runtime:** `Rust CLI + Stdio MCP + Gemini Extension`
- **Endpoint / Entry:** `stdio (`magents mcp`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `list_sessions`, `get_session`, `read_transcript`, `search_transcripts`, `session_digest`, `files_touched`
- `send_message`, `handoff`, `spawn_session`, `stop_session`, `inbox`, `ack`, `await_reply`, `reply`
- `search_memories`, `read_memory`, `create_memory`, `get_note`, `put_note`, `learn_collect`, `learn_state`

## Wiring & Configuration

```bash
gemini extensions install https://github.com/abnegate/magents
grok mcp add magents -- magents mcp
```

## Fleet Steps

1. Use `magents digest grok:latest` or `magents handoff` to transfer live context between Grok CLI (`~/.grok/active_sessions.json`) and Gemini CLI without copy-paste.
2. Use `spawn_session` with an isolated `--cwd` worktree for independent tasks.

## Gotchas & Guardrails

- `spawn_session` never adds `--yolo` or `--dangerously-skip-permissions`; host approval policies remain enforced.
