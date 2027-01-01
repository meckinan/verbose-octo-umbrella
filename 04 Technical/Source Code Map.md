---
reviewed: 2027-01-01
---

# Source Code Map

The 42 entries below are virtual module identifiers in the HTML import map. Prefix non-vendor entries with `game/src/` and vendor entries with `game/`. Import names omit extensions. Start with [[Technical Architecture]] for the specific build.

## Common investigations

- **Unexpected braking** · Trace player velocity and dive state, then SPEED conversion. Compare meter loss separately.
- **Incorrect draft** · Check the pool in cards, the boss count in run, the ready count in sim and the displayed offer in view/cards.
- **Unclear enemy** · Inspect behavior in enemies, shape in view/foes, sharpness in view/materials and final blur in view/post.
- **Missing cue** · Follow the simulation event into view/sound, then the sample definition in synth.

## Simulation and entry

| Module | Responsibility | Direct project imports |
|---|---|---|
| `main.js` | Boot, pause, fixed-step loop, level preparation and restart | config, sim, run, view/levelmesh, view/view, inputdom, view/hud, view/cards, view/ui, view/hints, view/sound |
| `config.js` | Provisional gameplay, presentation and simulation constants | — |
| `sim.js` | Simulation state, events, damage and stage loading | config, player, weapons, combat, enemies, mods, enemydeck, run, cards, rng, playground |
| `player.js` | Movement, collisions, hook, stomp and landing | config, speed, rng |
| `speed.js` | World-speed conversion, FOV and formatting | config |
| `rng.js` | Seeded random numbers, interpolation and noise | — |
| `weapons.js` | Weapon selection, shot states, reload and scope | config, rng |
| `combat.js` | Hitscan resolution against world and target shapes | config, rng |
| `enemies.js` | Population, pursuit, attacks, contact and reinforcement | config, rng |
| `mods.js` | Default enemy modifiers | — |
| `enemydeck.js` | Enemy draws, stacking and temporary cards | config, mods |
| `run.js` | Stage sequence, timer, transition and gates | config, rng, speed, levelgen, arena, bosses, cards |
| `levelgen.js` | Procedural course generation | world, geo, biomes, rng, config |
| `world.js` | Terrain, collision and hook queries | rng |
| `geo.js` | Low-poly geometry arrays | — |
| `biomes.js` | Four environment palettes and prop sets | geo, world, rng |
| `arena.js` | Boss bowl construction | world, levelgen, biomes, geo, rng, config |
| `bosses.js` | Boss behavior, phases and attacks | config, rng, enemies |
| `cards.js` | Player deck, EXP, draft and effect triggers | config, rng, combat, player |
| `playground.js` | Small movement test space | geo, world |
| `inputdom.js` | Keyboard, mouse and pointer lock | — |
| `rank.js` | Letter thresholds and S progression | config |

## View and audio

| Module | Responsibility | Direct project imports |
|---|---|---|
| `view/levelmesh.js` | Terrain and structure meshes | Three.js, view/materials, config, geo |
| `view/materials.js` | Shaders, lighting and blur masks | Three.js, view/textures, geo, config |
| `view/textures.js` | Procedural texture tiles | Three.js, rng |
| `view/view.js` | Camera, scene and render coordination | Three.js, config, speed, rng, geo, view/materials, view/post, view/fx, view/foes, view/cardfx, view/viewmodel, view/levelmesh, view/bossview |
| `view/post.js` | Bloom, selective blur, dither and outlines | Three.js, config |
| `view/fx.js` | Particle, beam and flash pools | Three.js, view/materials, config |
| `view/foes.js` | Enemy and projectile models | Three.js, view/materials, geo, rng, enemies |
| `view/cardfx.js` | World effects from player cards | Three.js, view/materials, geo, cards, config, rng |
| `view/viewmodel.js` | First-person arms and animation springs | Three.js, view/materials, geo, rng, view/guns |
| `view/guns.js` | Weapon models and poses | Three.js, view/materials, geo, config, rng |
| `view/bossview.js` | Boss models, attacks and reward gates | Three.js, view/materials, geo, config, run, rng |
| `view/hud.js` | Reticle, status, rank and alerts | config, speed, rank, rng, cards, enemydeck, run, view/cards |
| `view/cards.js` | Draft interface, card inventory and slots | enemydeck, cards, view/cardart |
| `view/cardart.js` | Canvas card illustrations | — |
| `view/ui.js` | Title, settings, pause, records and death screens | weapons, speed, rank |
| `view/hints.js` | Contextual early-run prompts | — |
| `view/sound.js` | Audio playback, mixing and event listeners | synth, rng |
| `synth.js` | Procedural sample and soundtrack definitions | — |

## Third-party

| Module | Responsibility | Direct project imports |
|---|---|---|
| `vendor/three.module.min.js` | Three.js renderer and public API | three.core.min |
| `vendor/three.core.min.js` | Three.js core types and math | — |

[[Gameplay Configuration]] · [[Game Design Document]]
