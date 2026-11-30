---
name: google-official-agent-skills
description: Adopt first-party Google SKILL.md playbooks for Gemini Interactions API, LiveAPI Service, LiteRT on Google Tensor (.litertlm), ADK, Cloud Run, BigQuery, and IAM/DPoP.
---
# google-official-agent-skills (Rank #5 — `google/skills`)

- **Upstream Repository:** [google/skills](https://github.com/google/skills)
- **License:** `Apache-2.0`
- **Target Runtime:** `SKILL.md Playbooks + Gemini/Claude/Codex Plugins`
- **Endpoint / Entry:** `https://github.com/google/skills`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- `LiteRT on Google Tensor` — Compile, benchmark, and package `.litertlm` NPU models
- `Gemini Interactions API` & `LiveAPI Service` — Official bidirectional multimodal voice/streaming patterns
- `Google Cloud Agent Registry` & `ADK` — Official agent discovery and deployment playbooks
- `DPoP Adoption & IAM Policy Simulator` — Cloud security and identity hardening

## Wiring & Configuration

CLI: `npx skills add google/skills` or `claude plugin marketplace add google/skills`

## Fleet Steps

1. Cherry-pick target `SKILL.md` modules (especaally `LiteRT on Google Tensor` for Pixel 11 Tensor G6 `.litertlm` and `LiveAPI Service`) into existing fleet hubs or `dsh-skills-anywhere`.
2. Pin exact commit SHAs in `skills-lock.json` when syncing upstream updates.

## Gotchas & Guardrails

- Do not bulk-install all 100+ Google skills into Spark UI; serve overflow via `dsh-skills-anywhere`.
