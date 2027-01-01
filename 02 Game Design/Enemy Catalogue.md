---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Enemy Catalogue

Nine regular archetypes from `config.js` and `enemies.js`. Index 0 is the first stage. Boss indices count toward eligibility. HP and EXP are base values before modifiers. Suggested responses need playtesting.

| Enemy | Source ID | HP | EXP | From index | Cue and response |
|---|---|---:|---:|---:|---|
| Chump | `chump` | 150 | 15 | 0 | Crouches before leaping. Step off the projected line or shoot during approach. |
| Puffer | `puffer` | 120 | 18 | 0 | Floats into the projected route in groups. Change height between volleys. |
| Cyclops | `cyclops` | 210 | 38 | 0 | Limited tracking and a flicker before a hitscan beam. Cut across its aim late. |
| Turtle | `turtle` | 240 | 42 | 0 | Shields the front and slides into the player. Stun with a stomp or flank. |
| Bomb Chaser | `bomber` | 80 | 24 | 0 | Copies velocity with a delay. Turn through a tight gap or shoot it near a pack. |
| Hornet | `hornet` | 90 | 20 | 1 | Flies alongside, glows and darts across the line. Change direction on the windup. |
| Anchor | `anchor` | 180 | 32 | 1 | Climbs overhead and drops weights to force a dive. Move sideways. |
| Jammer | `jammer` | 150 | 32 | 2 | Blinks closer and emits a ring that disables dash. Clear its pulse area early. |
| Gummer | `gummer` | 170 | 32 | 3 | Leaps and spits gum that suppresses extra jumps. Evade near the apex. |

## Bomb Chaser

A straight sprint lets it close. Its delayed correction makes a late swing, stomp or dash useful. At 27 m it can start a 0.75 s countdown. A self-detonation can hit the player within 24 m. Shooting the bomber triggers the enemy-damaging blast without the self-detonation hit on the player. Check the rear warning at full blur and the outcome near other enemies.

[[Enemy System]] · [[Boss Encounters]] · [[Player Health and Damage]]
