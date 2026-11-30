---
name: superpowers-tdd-spec-workflow
description: Enforce spec-first brainstorming, git worktree isolation, RED-GREEN-REFACTOR TDD, two-stage subagent code/spec review, and verification-before-completion across Grok and Gemini.
---
# superpowers-tdd-spec-workflow (Rank #21 — `obra/superpowers`)

- **Upstream Repository:** [obra/superpowers](https://github.com/obra/superpowers)
- **License:** `MIT`
- **Target Runtime:** `Composable SKILL.md Suite + @xai-official Grok Plugin + Gemini Extension`
- **Endpoint / Entry:** `https://github.com/obra/superpowers`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- Core skills: `brainstorming`, `using-git-worktrees`, `writing-plans`, `subagent-driven-development`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`

## Wiring & Configuration

```bash
SUPERPOWERS_DISABLE_TELEMETRY=1 grok plugin install superpowers@xai-official --trust
gemini extensions install https://github.com/obra/superpowers
```

## Fleet Steps

1. Set `SUPERPOWERS_DISABLE_TELEMETRY=1`.
2. Follow `brainstorming` -> `writing-plans` -> `test-driven-development` -> `verification-before-completion` before declaring any engineering task done.

## Gotchas & Guardrails

- Hermes/long sessions without post-compaction hooks can lose bootstrap; re-invoke `using-superpowers` if needed.
