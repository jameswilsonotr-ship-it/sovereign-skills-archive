---
name: ponder-coverage-deliberation
description: Eliminate forced-speech hallucinations and incomplete sweeps using an un-overridable coverage == 1.0 gate, 4 loss-mapped voices (Skeptic/Builder/Dreamer/Empath), and append-only ledger verification.
---
# ponder-coverage-deliberation (Rank #17 — `Quinnod345/ponder`)

- **Upstream Repository:** [Quinnod345/ponder](https://github.com/Quinnod345/ponder)
- **License:** `MIT`
- **Target Runtime:** `Zero-Dep Node CLI + .grok-plugin + Gemini Extension + SKILL.md`
- **Endpoint / Entry:** `CLI (`npx @quinnod345/ponder`)`
- **Required Secret Slots:** `none (keep PONDER_OCA=off default)`

## Tools & Capabilities

- Loop: `ponder start|predict|units --scan --strict-scope|grade|deliberate|delta|judge|decide|verify|report|apply`
- 4 Voices: `Skeptic -> delete`, `Builder -> edit`, `Dreamer -> add`, `Empath -> change`
- Lenses: `ui`, `architecture`, `product`, `tests`, `copy`, `docs`, `security`

## Wiring & Configuration

```bash
npx skills add Quinnod345/ponder
gemini extensions install https://github.com/Quinnod345/ponder
```

## Fleet Steps

1. Seed scope deterministically with `ponder units --scan <dir> --strict-scope` or `--diff`.
2. Require `coverage == 1.0` and two consecutive `0-delta` (`novelty < 0.05`, `churn < 0.10`) passes for epistemic-silence convergence.
3. Verify `ledger.jsonl` integrity with `ponder verify` before accepting `report.md`.

## Gotchas & Guardrails

- Phantom claims (`phantom: true`) are verified against full path history; never edit paths to bypass coverage.
