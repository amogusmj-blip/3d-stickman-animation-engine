# Transition, Camera & Overlap QA Patterns

## 1. Smooth Styx Pose Transition Helper
Use a deterministic helper so every mid-shot act/expression change blends cleanly via Styx's `from` and `k` properties:

```js
export function smootherstep(t) {
  const x = Math.max(0, Math.min(1, t));
  return x * x * x * (x * (x * 6 - 15) + 10);
}

/**
 * Deterministically blend from prevAct/prevExpr into nextAct/nextExpr over `blendSec`
 * starting at `switchTime` without mutating stateful frame history.
 */
export function setBlendedPerformance(actor, s, {
  prevAct, prevExpr,
  nextAct, nextExpr,
  switchTime,
  blendSec = 0.35,
}) {
  if (s < switchTime) {
    actor.state.from = null;
    actor.state.k = 1;
    actor.state.act = prevAct;
    actor.state.expr = prevExpr;
  } else if (s < switchTime + blendSec) {
    actor.state.from = { act: prevAct, expr: prevExpr };
    actor.state.k = smootherstep((s - switchTime) / blendSec);
    actor.state.act = nextAct;
    actor.state.expr = nextExpr;
  } else {
    actor.state.from = null;
    actor.state.k = 1;
    actor.state.act = nextAct;
    actor.state.expr = nextExpr;
  }
}
```

## 2. Camera-to-Actor `viewFor` Flip Guard
Keep continuous orbits inside `±42°` (`0.73 rad`) of the character's facing yaw (`facingYaw`):

```js
export function assertNoCardFlip(camPos, actorPos, facingYaw = 0) {
  const camYaw = Math.atan2(camPos[0] - actorPos[0], camPos[2] - actorPos[2]);
  const delta = Math.atan2(Math.sin(facingYaw - camYaw), Math.cos(facingYaw - camYaw));
  return Math.abs(delta) < 0.75; // Safe margin well below Styx's 1.047 rad (±60°) flip threshold
}
```

## 3. Mandatory 3-Point Boundary Strip Extraction (FFmpeg)
Inspect `start + 1`, `midpoint`, and `end - 2` for every shot (catches cut pops, late/early prop spawns, and end-of-move overlaps missed by midpoint-only sheets):

```powershell
# Example: extract 3-point strip for a shot spanning frames 274..394
ffmpeg -v error -y -i "$preview" -vf "select='eq(n,275)+eq(n,334)+eq(n,392)',scale=270:480,tile=3x1" -frames:v 1 "$qa\shot_strip.jpg"
```

## 4. Meticulous-Viewer Sign-Off Checklist
- [ ] Every mid-shot `act`/`expr` change uses `from`/`k` blending (`0.25–0.45 s`).
- [ ] Zero single-frame `front <-> side` card flips during camera orbits.
- [ ] Zero overlapping characters, hair-clipping props, or unattached props floating over torsos/faces.
- [ ] Consistent screen-left / screen-right axis maintained across cuts within every scene.
- [ ] Calm shots have zero artificial handheld jitter and settle smoothly for `≥ 0.4 s` on key reactions.
- [ ] VFX are physically scaled and color-harmonized (no oversized neon glows or screen-cluttering arrows).
- [ ] Thumbnails use real engine-rendered frames matching the exact video cast.
