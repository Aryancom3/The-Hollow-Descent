# The Hollow Descent

**v0.95 — Replayability & Finale Update**

An original first-person psychological horror game designed by Aryan Mhatre. The building has gone silent. Service Lift 06 is still operating. Rescue the living, identify impostors, and discover what happened at Site 06.

## Play locally

No dependencies, build step, server backend, or external assets are required. Open `index.html` in a modern browser, or run a local static server:

```sh
python -m http.server 8000
```

Then open http://localhost:8000. Use headphones for the full experience. Reduced scare effects and graphics settings are available.

## Features

- First-person 3D elevator, procedural environments, lighting, and audio.
- Three operations: Story, Incident, and Blackout.
- Procedurally generated encounter routes, randomized equipment faults, optional missions, and eight different entities.
- Eight outcomes, hidden evidence, and a playable final evacuation.
- Casebook, personal high scores, and replayable route seeds. Progress is stored locally in the browser.

## Controls

| Input | Action |
| --- | --- |
| WASD | Move |
| Mouse drag / arrow keys | Look |
| 1 / 2 | Admit / seal |
| 3 / 4 | Ask / UV scan |
| E | Inspect / interact |
| Q | Purge a compromised passenger |
| F | Flashlight |
| C | Face the lift doors |

Touch controls are available on mobile devices.

## Source

- `index.html` — UI and game layout
- `style.css` — responsive styling
- `engine.js` — 3D rendering and scene geometry
- `game.js` — gameplay, entities, audio, and events
- `replay.js` — generated operations, grading, and persistence
- `game-test.cjs` — automated simulation tests

Run tests with Node.js:

```sh
node game-test.cjs
```

The suite verifies 360 generated routes, all three modes, the rescue and containment mechanics, all eight endings, surface evacuation, and local profile persistence.

## Status

Independent browser game, pre-1.0. This version has local-only progress; no online accounts or global leaderboards.
