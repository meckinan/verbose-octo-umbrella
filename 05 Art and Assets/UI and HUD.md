---
implementation: present
playtest: partial
reviewed: 2027-01-01
---

# UI and HUD

## In play

Keep the reticle and hook candidate readable while showing SPEED, meter, multiplier, hearts, timer, ammo and EXP. A full EXP bar signals Q and shows stacked choices. Keep the Headbutt marker distinct from the next swing point. Hints track actions already learned.

## Speedometer

| Reading | Class | Cue |
|---|---|---|
| KM/H | Subsonic | White with targets at 100, 500 and Mach 1 |
| Mach 1 / 5 / 25 | Supersonic / Hypersonic / Extreme Velocity | Cyan, blue, violet |
| 1% / 90% C | Relativistic / Near Light Speed | Magenta, orange |
| 1.00 C | Light Speed | Gold |
| Above 1 C | Superluminal | Animated cosmic gradient and × FTL |

The thin upper track fills between milestones. The original momentum meter sits below it. Above light speed the next targets are 2, 5, 10, 25, 50 and 100×, then 1, 2 and 5 per decade. Large values abbreviate and eventually use scientific notation.

Celebrations follow the highest class reached in the current run. A jump across multiple bands shows the highest event, combining breach and FTL if crossed together. Level transitions reset the live reading and keep the celebration history. A new run clears it. Reduced-motion mode disables the moving gradient and burst. Menus format raw records using the same conversion.

**Owner playtest** · Display passed. See [[Testing Log#QA-001 · Speedometer owner playtest|QA-001]] for the Level 1 crossing. Readout width and overlap with rank, hearts and hints still need checks at several window sizes. See [[Speed and Momentum]].

## Rank display

D starts at 0, C at 24, B at 45, A at 85 and S at 140. Each further S requires ×1.28 speed. The HUD fills 18 positions horizontally. Later ranks repaint those positions with another finish and show a numeric S count. The displayed rank eases down when speed falls. Test the 18-to-19 transition for obstruction.

## Interruptions

Q opens the three-card table. Pause provides the gun and deck view. Escape exits fullscreen. Death shows a run summary and restart. Normal course exits flow directly into the next stage. See [[Controls and Input]] and [[Run Structure and Progression]].

Source · `rank.js`, `view/hud.js`, `view/cards.js`, `view/ui.js`, `view/hints.js` · [[Visual Effects]]
