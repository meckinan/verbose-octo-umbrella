---
implementation: present
playtest: partial
reviewed: 2027-01-01
---

# Speed and Momentum

**SPEED** is the number the player grows. **World speed** controls distance travelled. **Momentum** is a meter contributing to the multiplier. Losing meter on damage should leave the player moving.

## From reward to movement

A typical gain adds a flat amount plus a share of current SPEED, multiplied by the current multiplier and gain modifiers. The game converts the result back to movement. Through 60 the two speed measures match. Above 60 world speed follows a logarithm. Beyond 1,500 a square-root curve on the log slows the growth further. There is no intended gameplay ceiling. A stomp can temporarily increase actual motion above the base.

## Display conversion

The meter uses stylized units. Start at 3.6 KM/H per internal SPEED through Mach 1 (1,235 KM/H). A power curve then reaches 1 C (1,079,252,848.8 KM/H) at 10 million SPEED. Beyond that point, the FTL multiple is SPEED divided by 10 million. The threshold is provisional. This is independent of world velocity, S rank and the clock. Card factors apply to internal SPEED, so the visible ratio may differ on the curved section.

The design target is a 30-minute typical run with first FTL around minutes 20–22. Faster runs can break through earlier. The owner reached FTL in under two minutes by staying in Level 1. Typical-run pacing is still unmeasured. See [[Bugs and Issues#BAL-001]]. See [[UI and HUD#Speedometer]].

## Multiplier

- Start at ×1. Add permanent boss reward carry, previous-stage carry, card bonuses, meter contribution and temporary kill stacks.
- Above 24 m/s the meter builds faster airborne or on a rope than on the ground. Below the threshold it decays. Clean releases, perfect landings, dashes and kills add meter.
- A full ordinary meter adds ×1.5. Perpetual Motion lifts the meter ceiling. Kills add 0.25 up to 3 with a 5 s timer. A hit removes 0.28 meter and halves the kill stack.
- At stage exit, motion eases down over the transition. The next stage gets a temporary bonus of 0.16 × log₂(1 + exit SPEED / 100). The boss multiplier gate separately retains a share for the run.

**Check** · Compare two runs with similar SPEED and different meters. Damage should change future gain without an abrupt drop in motion. Compare rank and FOV at the two curve boundaries.

Source · `speed.js`, `player.js`, `run.js` · [[UI and HUD]] · [[Gameplay Configuration]] · [[Player Health and Damage]]
