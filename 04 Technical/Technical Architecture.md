---
reviewed: 2027-01-01
---

# Technical Architecture

## Local baseline

| Item | Source inspection · 2027-01-01 |
|---|---|
| File | [SSSWING-Stable.html](../Game/Stable/SSSWING-Stable.html) |
| SHA-256 | `5D1AB132116B98A2FEAC6A485EBA366C919BF67E0CFE2921B11B6C2255297DC2` |
| Entry | Inline module imports `game/src/main.js` through the document import map |
| Bundle | 40 first-party JavaScript modules and two Three.js modules encoded as base64 data URLs |
| Rendering | Three.js r184 WebGL renderer, DOM screens, canvas reticle and card art |
| Simulation | Fixed 120 Hz step with a 12-step per-frame budget. Main loop owns level preparation. |
| Persistence | Browser local storage for settings, records and learned hints |
| Workspace | Windows, repository root opened as the vault. Obsidian MCP Connector installed. |
| Remotes identified | GitHub `meckinan/verbose-octo-umbrella` and [Patch project](https://patch.gg/games/meckinan/verbose-octo-umbrella) |

## Trace a frame

`inputdom.js` updates the input state. `main.js` accumulates time and advances `sim.js`. Movement, weapons, enemy behavior and run rules update the shared state. Events feed the HUD, visual effects and sound. The render layer builds Three.js objects from geometry and level data. See [[Source Code Map]].

## Safe inspection and launch plan

The module paths are virtual. The supplied Game directory has a bundled HTML file, with no separate editable source tree or build script identified there. For inspection, read the import map as JSON and decode the data URLs as UTF-8. Trace the affected module and configuration before editing.

For a local browser check, serve only `Game/` on loopback, for example with `python -m http.server 8000 --bind 127.0.0.1` from that directory. Select the HTML in the listing. Check console, renderer, pointer lock and sound before recording [[Testing Log]] results. This launch procedure is proposed.

## Still unverified

Compare editable project sources with this bundle. Establish the export command, asset import formats, Blender pipeline, offline dependencies and clean-machine compatibility. A matching project handle alone cannot establish build equivalence. See [[Patch and Blender Workflow]] and [[Submission Checklist]].
