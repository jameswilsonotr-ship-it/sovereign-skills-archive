---
name: bulkhead-multi-agent-guard
description: Prevent concurrent agent sessions from killing shared processes, stealing ports, committing cross-session edits, or OOM-freezing the host using zero-delete PreToolUse hooks.
---
# bulkhead-multi-agent-guard (Rank #19 — `dooly6276/claude-bulkhead`)

- **Upstream Repository:** [dooly6276/claude-bulkhead](https://github.com/dooly6276/claude-bulkhead)
- **License:** `MIT`
- **Target Runtime:** `Zero-Dep PreToolUse Hooks + CLI + Gemini Extension`
- **Endpoint / Entry:** `CLI (`npx claude-bulkhead`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- Guards: `kill-guard`, `port-guard`, `memory-guard` (`bulkhead-slot`), `checkout-guard`, `disk-guard`, `wait-guard`, `orphan-reaper`, `basics`, `edit-guard`, `secrets-guard`
- CLI: `bulkhead status|top|log|doctor|explain|allow <code>|worktree add|reap|setup gemini`

## Wiring & Configuration

```bash
npx claude-bulkhead setup gemini --write
bulkhead doctor
```

## Fleet Steps

1. Use `bulkhead` instead of destructive cleanup tools on multi-agent hosts.
2. Enable `memoryGuard.autoQueue: true` so heavy builds/tests queue cleanly via `bulkhead-slot`.

## Gotchas & Guardrails

- Project-level `.claude/bulkhead.json` can only tighten guards; loosening requires global `~/.claude/bulkhead/config.json`.
