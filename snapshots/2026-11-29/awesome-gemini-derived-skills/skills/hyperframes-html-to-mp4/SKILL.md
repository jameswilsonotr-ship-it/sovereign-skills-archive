---
name: hyperframes-html-to-mp4
description: Compile plain HTML/CSS/GSAP/Three.js/SVG animations deterministically frame-by-frame into FFmpeg MP4/MOV without React/Webpack overhead, using 9 specialized skills and frame.md.
---
# hyperframes-html-to-mp4 (Rank #25 — `heygen-com/hyperframes`)

- **Upstream Repository:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **License:** `Apache-2.0`
- **Target Runtime:** `9 SKILL.md Skills + Gemini Extension + Local/Colab FFmpeg CLI`
- **Endpoint / Entry:** `CLI (`npx hyperframes render`)`
- **Required Secret Slots:** `none (local/Colab CLI)`

## Tools & Capabilities

- Core skills: `/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry` (450+ blocks), `/media-use`, `/reverse-any-video`, `/style-sampling`
- On-demand: `/figma`, `/slideshow`, `/remotion-to-hyperframes`
- CLI: `npx hyperframes init|preview|render|skills update`

## Wiring & Configuration

```bash
npx skills add heygen-com/hyperframes
npx hyperframes init my-video && npx hyperframes render
```

## Fleet Steps

1. Use `GIT_LFS_SKIP_SMUDGE=1` when cloning on Colab.
2. Use `frame.md` specs + `/hyperframes-registry` blocks for kinetic HUD overlays, captions, and charts alongside LatentSync video pods.

## Gotchas & Guardrails

- Requires Node.js `22.19+` and `FFmpeg`; local CLI is 100% free (skip optional $25/mo Studio Pro).
