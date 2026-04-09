# CLAUDE.md

## Project Overview

**Space Rocket Launch** is a self-contained HTML5 Canvas animation that simulates a rocket launch sequence. A single file — `index.html` — contains all HTML structure, CSS styles, and JavaScript logic. No build tools, package managers, or external dependencies are required.

Open `index.html` directly in any modern browser to run it. Click **LAUNCH** to start a 10-second countdown followed by an animated liftoff.

---

## Repository Structure

```
space-rocket-launch/
├── index.html   # The entire application (HTML + CSS + JS, ~631 lines)
└── CLAUDE.md    # This file
```

There are no configuration files, no `package.json`, no test suite, and no build process.

---

## Code Architecture

All JavaScript lives in a single `<script>` block inside `index.html`. The code is organized into clearly separated sections using banner comments:

```
// ─── Constants & State ──────────────────────────────────────────────────────
// ─── Initialization ─────────────────────────────────────────────────────────
// ─── Particle Spawning ──────────────────────────────────────────────────────
// ─── Drawing ────────────────────────────────────────────────────────────────
// ─── Update ─────────────────────────────────────────────────────────────────
// ─── Render ─────────────────────────────────────────────────────────────────
// ─── Main Loop ──────────────────────────────────────────────────────────────
// ─── Event Handlers ─────────────────────────────────────────────────────────
// ─── Utilities ──────────────────────────────────────────────────────────────
```

### State Machine

The `phase` variable drives the entire simulation. Valid transitions:

```
idle → countdown → launch → space → idle (on canvas click)
```

| Phase       | Description                                      |
|-------------|--------------------------------------------------|
| `idle`      | Initial state, LAUNCH button visible             |
| `countdown` | 10-second timer with pre-ignition effects        |
| `launch`    | Rocket ascending, physics active, HUD shown      |
| `space`     | Rocket reached altitude threshold, HUD shown     |

### Key State Variables

| Variable       | Purpose                                            |
|----------------|----------------------------------------------------|
| `phase`        | Current simulation phase (see above)               |
| `rocketX/Y`    | Rocket world position                              |
| `rocketVY`     | Vertical velocity (increases with thrust)          |
| `camY`         | Current camera Y offset (smooth-follows rocket)    |
| `targetCamY`   | Camera interpolation target                        |
| `flames[]`     | Active flame particle objects                      |
| `smokeParticles[]` | Active smoke particle objects                  |
| `explosions[]` | Active ground explosion particle objects           |
| `stars[]`      | Static star field (generated once in `init()`)     |

### Particle System

Each particle type is an object with a `life` property (0–1). Every frame, `life` is decremented by a `decay` amount; particles with `life <= 0` are filtered out.

- **Flames** — 4 spawned per frame during launch; short lifespan, radiate from engine bell
- **Smoke** — 1 spawned every 3 frames during launch; expands in radius as it ages
- **Ground explosions** — 80 spawned once at ignition; radiate outward with fixed velocity

### Physics

Updated in `update(dt)`:

```js
thrust = 0.18 + frameCount * 0.0003   // increases over time
rocketVY = min(rocketVY + thrust, 22) // velocity capped at 22 units/frame
rocketY -= rocketVY                    // upward movement
```

The rocket angle oscillates slightly with `Math.sin` to simulate roll.

### Camera

Smooth follow using linear interpolation each frame:

```js
camY += (targetCamY - camY) * 0.06
```

`targetCamY` tracks the rocket's world Y position, keeping the rocket centred on screen during ascent.

### Render Order (per frame)

1. Sky gradient (`drawSky`)
2. Stars (`drawStars`)
3. Ground / launch pad / support tower (`drawGround`)
4. Smoke particles (`drawSmoke`)
5. Ground explosion particles (`drawExplosion`)
6. Flame particles (`drawFlames`)
7. Rocket (`drawRocket`)
8. HUD overlay (`drawHUD`) — only during `launch` / `space` phases
9. Launch flash overlay — brief white flash at ignition

---

## Development Workflow

### Running the project

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it with any static file server (e.g., `python3 -m http.server`).

### Making changes

Edit `index.html` directly. There is no compilation, transpilation, or bundling step. Reload the browser to see changes.

### Testing

There is no automated test suite. Verify changes by interacting with the animation in-browser:

1. Check that the countdown displays correctly (10 → 0)
2. Confirm flame/smoke particles appear and fade naturally
3. Confirm the camera follows the rocket smoothly
4. Confirm the HUD shows altitude, velocity, and fuel during flight
5. Confirm clicking the canvas during the `space` phase resets to idle

### Git

Work on feature branches. The active development branch is `claude/add-claude-documentation-7DbOc`. Push with:

```bash
git push -u origin <branch-name>
```

---

## Key Conventions

- **No external dependencies** — keep the project as a single, self-contained `index.html`. Do not introduce npm, bundlers, or CDN imports without strong justification.
- **Vanilla JS only** — no TypeScript, no frameworks. ES6+ features (const/let, arrow functions, destructuring) are fine.
- **Section banner comments** — maintain the existing `// ─── Section ──...` style when adding new logical sections.
- **Descriptive names** — variables and functions should be self-documenting (`spawnGroundExplosion`, `targetCamY`, `rocketVY`).
- **Delta time** — all physics and animation updates should use the `dt` parameter passed by the main loop for frame-rate independence.
- **Particle lifecycle** — new particle types must include `life` and `decay` fields and be filtered out when `life <= 0`.
- **Phase guard** — drawing and update logic must check `phase` before acting (e.g., don't spawn flames during `idle`).
- **Canvas coordinate system** — Y increases downward. Upward movement is represented as negative `rocketVY` applied to `rocketY`.

---

## Utility Functions

| Function                         | Purpose                                   |
|----------------------------------|-------------------------------------------|
| `lerp(a, b, t)`                  | Linear interpolation                      |
| `roundRect(ctx, x, y, w, h, r)` | Draw a rounded rectangle on a 2D canvas   |

---

## Extending the Project

Common extension points:

- **New particle effects** — follow the flame/smoke pattern (spawn array, per-frame update with `life -= decay`, draw with `ctx.globalAlpha = particle.life`)
- **New phases** — add a new string to the phase state machine and guard all relevant draw/update functions
- **New HUD metrics** — add to `drawHUD()`, drawing additional text/bars alongside altitude and velocity
- **Responsive canvas** — the `resize` listener at the bottom of the script already handles window resizing; update `init()` if new layout-dependent constants are added
