---
reviewed: 2027-01-01
---

# Gameplay Configuration

The virtual `game/src/config.js` exports `CFG`. Values are **provisional** for the build in [[Technical Architecture]]. Distances use metres, times use seconds and most angles use degrees. Check calculations and overrides in the consuming module.

| Area | Where to look | Starting values and related check |
|---|---|---|
| Display only | dial.light | 10,000,000 internal SPEED per C. Adjust after timed runs. See [[Speed and Momentum]]. |
| Step budget | sim | 120 Hz, 12 steps per frame. Compare frame pacing under load. |
| Movement | player, landing, hook, dash, stomp | Run 17 m/s, dash cooldown 1.5 s, tap/hold dive 30°/50°. See [[Movement System]]. |
| Conversion | speed, momentum | Bends at 60 and 1,500. Retention threshold 24 m/s. See [[Speed and Momentum]]. |
| Weapons | shotgun, sniper | Shotgun 9 × 9 before falloff, full range 75 m, max 320 m. Sniper 120 out to 1,600 m. |
| Enemies | enemies.types, enemies.hunt, crowd | Per-type HP, size, EXP and eligibility. Pursuit budget and immunity windows in [[Enemy System]]. |
| Progression | exp, cards, enemyDeck | Initial threshold 100, growth ×1.2, share 1/3. See [[Card System]]. |
| Course | level, run | Length 9,500 m then +1,000 m per normal course. Boss clock 330 s. |
| Bosses | bosses | Per-copy and per-cycle factors. See [[Boss Encounters]]. |
| Visibility | view, rank | Base FOV 100° at 16:9. Rank step ×1.28. Check persisted user settings. |

## Values defined elsewhere

Card caps, one-use flags and unlocks live in `cards.js`. Enemy card effects live in `enemydeck.js`. The clean-release check is in `player.js`. Settings and records live in `view/ui.js`. See [[Source Code Map]].

For a balance comparison, record the seed, stage, deck, old and new values and observed outcome. Compare equal routes at ordinary and extreme speed in [[Testing Log]].
