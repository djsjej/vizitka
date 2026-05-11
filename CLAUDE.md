# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A minimal browser-based space shooter ("Космический шутер"). The entire app — markup, styles, and game code — lives in a single self-contained `index.html`. There is no build system, no dependencies, no package manager, and no test suite.

## Running

Open `index.html` directly in a browser. There is nothing to install or compile. For a local server (useful if you later add modules or fetch resources): `python3 -m http.server` from the repo root, then open `http://localhost:8000/`.

## Architecture (`index.html`)

All game code is wrapped in a single IIFE at the bottom of the file. The structure is:

- **DOM**: a fullscreen `<canvas id="game">`, a `#hud` for the score, and a `#overlay` that doubles as the start menu and Game Over screen.
- **`state` object**: the single source of truth. `state.mode` is a small state machine with values `'menu' | 'playing' | 'gameover'`; it gates both `update()` and which UI is shown. `state` also holds `player`, `bullets`, `asteroids`, `score`, and the `spawnTimer` / `shootCooldown` accumulators.
- **Game loop**: `requestAnimationFrame(loop)` runs continuously. `dt` is computed from `performance.now()` and **clamped to `0.05`s** to keep physics stable after tab switches — preserve this clamp if you refactor the loop.
- **Input**: a `keys` map is updated from `keydown`/`keyup`. `ArrowLeft`, `ArrowRight`, and `Space` have their default browser behavior prevented; add any new gameplay keys to that list to avoid scrolling/space-activates-button glitches.
- **Spawning & physics**: asteroids spawn on a randomized timer, move with `vy`, and are filtered out when off-screen. Bullets are similarly time-stepped and filtered. Collisions use `rectCircleHit` (AABB-vs-circle); reuse it rather than adding a second collision routine.
- **Resize**: `resize()` sets canvas pixel size to `window.innerWidth/Height` on load and on `resize` events. Coordinates are in CSS pixels — there is no separate world/screen space.

When adding entities (enemies, bonuses, bosses per the roadmap), follow the existing pattern: a plain object array on `state`, advanced inside `update(dt)`, drawn inside `draw()`, filtered for off-screen removal, and collision-checked against the player and/or bullets.

## Conventions

- **Language**: all user-facing strings (HUD, overlay, button labels) are in Russian. Keep new UI text in Russian to match the existing tone.
- **No external assets**: graphics are drawn procedurally on the canvas (no images, no audio files). The README explicitly frames this as a constraint; prefer canvas drawing primitives over adding asset files.
- **One file**: keep everything in `index.html` unless the user explicitly asks to split into modules. The "single file, no deps" property is a stated feature of the project.

## Roadmap (from README)

Planned additions, not yet implemented: levels, enemies, bosses, bonuses, and a synthwave visual style. Treat these as the natural direction when the user asks for "next steps" or feature ideas.
