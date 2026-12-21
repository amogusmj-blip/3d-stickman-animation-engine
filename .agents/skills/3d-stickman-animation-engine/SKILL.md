---
name: 3d-stickman-animation-engine
description: Create, revise, preview, and render local 3D animated shorts with physically lit Styx characters, real licensed 3D architectural environments, dynamic shadows, continuous camera moves, configurable audio/captions, and automated QA.
---

# 3D Stickman Animation Engine

Work from the repository root. Follow the shared, platform-independent [Production Standards](../../../PRODUCTION_STANDARDS.md), the [full production skill](../../../.claude/skills/claude-3d-animated-shorts/SKILL.md), and the [production workflow](../../../.claude/skills/claude-3d-animated-shorts/references/production-workflow.md).

- For installation, upgrading, and the first render in Antigravity on Windows, follow [ANTIGRAVITY.md](../../../ANTIGRAVITY.md) and [README.md](../../../README.md).
- For a new short, create an external workspace with `node .claude/skills/claude-3d-animated-shorts/engine/production/new-episode.cjs <episode-name>`. Keep episode scenes, downloaded assets, narration, caches, and renders outside the Git checkout.
- Use browser research to acquire commercially usable CC0/CC-BY 3D models, HDRIs, and PBR textures, track them in `assets-manifest.json`, and validate/generate `ASSET_SOURCES.md` via `engine/production/assets-manifest.cjs`.
- Build genuine, non-overlapping 3D Blender sets (`loadStyxSet`, `loadStyxProp`) with physically lit, shadow-casting Styx characters (`litCharacters: true`, `applyHdriEnvironment`, `configureShadowLight`) and collision-free sitting (`seatStyxActor`).
- Respect configurable audio and subtitle requirements (`--no-music`, `--minimal-sfx`, `--no-sfx`, `--hard-cut-frame`, optional captions).
- Before authoring `plan.json`, Styx acting/expressions, multi-part episodes, or 3D glass/particle effects, consult [Production Cheatsheet & QA Lessons](references/production-lessons.md) for canonical enums, valid Styx `ACTS`/`EXPR` keys, Poly Haven CC0 retry downloads, and 9:16 framing guardrails.
- Always pair with the [styx-cinematic-polish](../styx-cinematic-polish/SKILL.md) skill for smooth `from`/`k` pose transitions, `±42°` card-flip prevention, strict silhouette/prop clearance, 180-degree screen continuity, grounded non-AI aesthetics, and 3-point boundary QA scrubbing.
- Render a preview (`--preview`), visually inspect the `.shots.jpg` contact sheet and key frames, fix any glitches, export the final MP4 with `--prune-cache`, and verify via `ffprobe`.
