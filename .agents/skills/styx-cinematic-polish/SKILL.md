---
name: styx-cinematic-polish
description: >-
  Use when directing, animating, reviewing, or refining Styx 3D stickman shorts and
  thumbnails to ensure smooth non-overlapping animation, grounded non-AI aesthetics,
  clear spatial continuity, and meticulous frame-boundary visual QA.
---

# Styx Cinematic Polish & Anti-AI Craftsmanship

Apply this skill alongside `3d-stickman-animation-engine` whenever blocking character performances, authoring camera choreography, designing VFX/thumbnails, or running visual QA.

## 1. Smooth Skeletal Transitions (Zero Pose Snaps)
- **Always blend `act` and `expr` changes** using Styx's native `from` + `k` interpolator in `kit.mjs` over `0.25–0.45 s` (`6–11 frames` at 24 fps, `8–14 frames` at 30 fps) with quintic ease-in-out—never switch `actor.state.act` abruptly inside a continuous shot.
- **Keep `lf` continuous** within the same act; only reset `lf` at a hard scene cut or after a completed `from -> act` blend.
- **Avoid rapid micro-switching:** Hold each primary gesture/expression at least `1.2–2.0 s` so every physical beat has anticipation, action, and readable settle.

## 2. Prevent 2.5D Card Flips & Silhouette Overlaps
- **Respect the `±42°` safe orbit envelope:** Styx `viewFor` snaps between `front`, `side`, and `back` cards at `±60°` (`1.047 rad`). Never orbit a live camera past `±42°` (`0.73 rad`) from an active Styx actor's facing yaw during a continuous shot.
- **Enforce strict spatial separation:**
  - Co-actors in the same shot: `≥ 0.85 m` lateral clearance and distinct foreground/midground depth lanes so heads, hair, and limbs never overlap.
  - Non-attached 3D props, walls, panes, and furniture: `≥ 0.50 m` clearance from the Styx card plane (and `seatStyxActor` clearance `≥ 0.18 m` forward of backrests).
  - Never float an unattached prop in front of a character's torso or face; either attach grip-calibrated props via `actor.attachProp(...)` or stage them cleanly beside/below chest level.

## 3. Spatial Continuity (Zero Viewer Disorientation)
- **Lock a consistent 180-degree screen axis per sequence:** Keep the hero on a consistent screen side (e.g., left-third looking right toward the window/subject) across related shots. If changing sides, motivate it with a visible camera track or clear establishing cut.
- **One clean motivated camera move per shot:** Prefer a single smooth dolly, lateral track, crane, or gentle push-in with quintic easing (`smootherstep`) and a `0.4–0.9 s` settle hold on payoffs and reactions.
- **Ban constant synthetic wobble:** Use `sway = 0` or micro-gimbal drift (`≤ 0.002 m`) on calm/explanatory shots. Reserve handheld shake strictly for physical impacts, panic, or turbulence.
- **Honor shot rhythm:** Minimum `2.2 s` per explanatory shot; avoid frantic 1-second multi-angle cutting that prevents viewers from reading the 3D space.

## 4. Grounded, Non-AI Visual Craftsmanship
- **Restrained, physically grounded VFX:** Never use giant glowing neon orbs, screen-covering cartoon arrows, or flat additive cones across faces. Keep force lines, cracks, airflow, and mist thin, subtle, physically scaled, and color-harmonized with the real set lighting.
- **Unified art direction & native thumbnails:** Never mix AI-generated Pixar/photoreal characters into a Styx production or its thumbnails. Build thumbnails and promotional stills directly from real engine-rendered `1080×1920` frames with clean vector typography and callout insets so the thumbnail matches the video 100%.

## 5. Boundary & Motion-Scrub QA (Beyond Midpoint Contact Sheets)
Before exporting any final MP4, follow [Transition & Overlap QA](references/transition-and-overlap-qa.md):
1. Inspect a **3-point contact strip per shot** (`start + 1`, `midpoint`, `end - 2`) plus every mid-shot act-change frame—not just the single midpoint tile.
2. Verify **zero `viewFor` card flips** inside continuous shots.
3. Verify **zero character-to-character, character-to-prop, or text-to-face overlaps** across the entire duration of every shot.
4. Watch the preview muted at real speed (or scrub 4 fps strips across cuts) to confirm clear spatial continuity and natural pacing before full-resolution render.
