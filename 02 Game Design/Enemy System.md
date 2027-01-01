---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Enemy System

**Design** · Every type should have an opportunity to attack at high speed. Good changes of direction evade pursuit. Simply holding forward should leave the player vulnerable.

## Population and pressure

- A normal level starts from a placement budget of 300 + 30 × stage index before modifiers. Opening restrictions, packs, sky coverage and reinforcements affect the actual population. Flyers have a 1.25 size factor.
- Active hunters match pace. The simultaneous limit begins at four and rises to fifteen. Pursuit lasts 8–14 s before rest. Other enemies can take over. Shared attack timing spaces out rams.
- Threats use leading shots, limited tracking, area effects and contact. Aim changes must stay readable through [[Visual Effects]]. Damage and control are separate in [[Player Health and Damage]].

## Enemy deck

The loader in `sim.js` draws on standard terrain stages after index 0. The first course and boss stages skip the normal draw. Cards stack through the run. Each counted modifier contributes to the deck EXP bonus at 12% per card. The Dealer can add temporary cards cleared after the fight.

| Card | Max | Effect |
|---|---:|---|
| Full House | 3 | A third more of them. |
| Growth Spurt | 2 | Bigger and tougher. Also easier to hit. |
| Seeing Double | 1 | Laser eyes fire two beams. |
| Owl Neck | 2 | Laser eyes turn faster. |
| Too Much Coffee | 3 | They attack more often. |
| Fastball | 2 | Their shots fly faster. |
| Beach Balls | 2 | Their shots are huge. |
| Pass It Around | 2 | One more shot in every volley. |
| Bouncy Castle | 2 | Their shots bounce off the floor. |
| Jackpot | 3 | Tougher, and worth far more EXP. |

**Check** · Compare first and second course draws and Dealer cleanup. Observe whether a turn breaks pursuit at high speed and whether the player can read a ram.

Source · `enemies.js`, `enemydeck.js`, `mods.js`, `sim.js` · [[Enemy Catalogue]] · [[Boss Encounters]]
