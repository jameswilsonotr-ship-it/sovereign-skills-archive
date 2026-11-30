---
name: last30days-live-signal-recon
description: Run engagement-weighted last-30-day OSINT recon across Reddit, HN, Polymarket, GitHub, US Patents, arXiv, Techmeme, Yahoo Finance, and careers pages with zero API keys.
---
# last30days-live-signal-recon (Rank #24 — `mvanhorn/last30days-skill`)

- **Upstream Repository:** [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **License:** `MIT`
- **Target Runtime:** `SKILL.md + .grok-plugin + Gemini Extension + Rust Core`
- **Endpoint / Entry:** `https://github.com/mvanhorn/last30days-skill`
- **Required Secret Slots:** `none (core 8+ sources) / optional SCRAPECREATORS_API_KEY`

## Tools & Capabilities

- `/last30days <topic>` — Parallel multi-platform search scored by upvotes, likes, and Polymarket odds
- Company signals: Patent Secret Signals & Jobs Page Secret Signals
- `python3 skills/last30days/scripts/last30days.py --preflight` — Audit planned reads/writes before execution

## Wiring & Configuration

```bash
grok plugin marketplace add mvanhorn/last30days-skill && grok plugin install last30days
npx skills add mvanhorn/last30days-skill -g
```

## Fleet Steps

1. Use `--preflight` to inspect planned writes/cookie usage before running.
2. Feed Polymarket odds, HN consensus, and Patent/Jobs secret signals into `sovereign-research-engine`.

## Gotchas & Guardrails

- Do not install both the marketplace plugin and `npx skills` copy on the same harness to avoid duplicate slash commands.
