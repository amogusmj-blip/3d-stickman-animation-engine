# Production Cheatsheet & 9:16 Visual QA Lessons

## 1. Canonical `plan.json` Camera Enums (`camera.mjs`)
Always use valid enum strings so `render-production.cjs --validate` passes on the first run:
- **`framing`**: `extreme-close-up`, `close-up`, `medium-close-up`, `medium`, `wide`, `extreme-wide`, `over-the-shoulder`, `point-of-view`, `low-angle`, `high-angle`, `top-down`, `macro`, `cross-section`, `environmental-reveal`, `reaction`
- **`movement`**: `static`, `dolly-push`, `dolly-pull`, `crash-zoom`, `snap-zoom`, `whip-pan`, `tracking`, `orbit`, `crane`, `pedestal`, `handheld`, `parallax`, `rack-focus`, `follow`, `reveal`, `recoil`

## 2. Valid Styx `ACTS` & `EXPR` Keys (`styx/local/kit.mjs`)
- **`act`**: `idle`, `walk`, `pull`, `talk`, `push`, `point`, `cross`, `flex`, `shrug`, `slump`, `bounce`, `cheer`, `tired`, `tiredWalk`, `wink`, `lookSide`, `think`, `present`, `proud`, `eureka`, `wave`
- **`expr`**: `neutral`, `happy`, `fake`, `sad`, `smirk`, `worried`, `surprised`, `closed`, `wink`, `angry`, `smug`, `tired`, `proud`, `rage`, `grin`, `shock`
- **`attachProp` anchors**: `head`, `leftHand`, `rightHand`, `leftFoot`, `rightFoot` (mark custom Three.js props with `userData.styxProp = true` so lit Styx shader passes skip them).

## 3. Voiceover-Master Timing & Multi-Part Episodes
- Measure exact supplied voiceover duration (`ffprobe`) and phrase boundaries (20 ms RMS segmentation) before creating `plan.json`; always size `plan.duration` to fit the full narration (never truncate to a nominal 60 s target).
- For multi-part series (e.g., Part 1 + Part 2 standalone `.mp4` exports), share one external episode workspace (`cast.json`, shared 3D set/prop/VFX modules, downloaded HDRIs/textures) with separate `plan-part1.json`/`part1.html` and `plan-part2.json`/`part2.html`, exporting separate files under `<episode>/out/` to guarantee character/lighting continuity while respecting `outsideRepository`.

## 4. Poly Haven CC0 Asset Pipeline
- Query `https://api.polyhaven.com/files/<asset_id>` for 1k `.hdr` and PBR texture maps (`Diffuse`, `nor_gl`, `Rough`).
- Download with retry + backoff and `ThreadPoolExecutor` to handle transient SSL handshake timeouts cleanly, then validate `assets-manifest.json` via `engine/production/assets-manifest.cjs`.

## 5. 9:16 Visual QA & 3D Shader Guardrails
- **Protect face sightlines**: Place held/chest-staged props at `y ≈ 0.82–0.88` (scale `≤ 0.7`) and offset desk dressing (`radio`, `lamp`) clear of the character's head.
- **No beige face washout**: Keep additive volumetric sunbeams subtle (`opacity ≤ 0.05`) and positioned behind/beside the character rather than directly between the camera and face.
- **No 1px `LineSegments` for hero VFX**: Chrome ANGLE renders 1px lines too faintly for cracks or wind/suction streaks; build fractures and streaks from thin 3D `CylinderGeometry` / `InstancedMesh` geometry (`r ≈ 0.005–0.008`).
- **Transparent multi-layer cutaways**: Keep refractive acrylic panes at `opacity: 0.22–0.30` with distinct beveled rims, and frame at a `35°–45°` three-quarter angle pulled back (`2.8–3.2 m`) so both the character and all layers sit inside 9:16 safe zones.
- **Keep particle volumes behind the lens**: Constrain storm/ice particle Z-spread tightly to the exterior subject plane so streaks never clip close across the camera.
