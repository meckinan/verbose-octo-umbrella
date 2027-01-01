---
reviewed: 2027-01-01
---

# Playtest History

Historical owner feedback and reported responses, in revision order. The owner confirms these changes have been applied. Original test dates, build IDs and measurements for the final version were not supplied. See [[Testing Log]] for fresh verification.

| Revision | Owner feedback | Implementation response | What to recheck |
|---|---|---|---|
| 12 | Preserve feel, lighting and blur. Improve sky visibility, fullscreen exit and music priority. | Separate target treatment, larger flyers, aerial groups and Escape/P split. Music was pending then. | Track a far hook and a near enemy simultaneously. |
| 13 | Static, fragile enemies were too easy. Introduce a speed-matching bomb carrier. | Active pursuit, staggered hunters, higher durability and a delayed-copy bomber. Hornet retained. | Straight sprint versus the same route with a sharp turn. |
| 14 | Lamps broke incidentally, beams missed high players and bosses died too soon. | Eight lamps, vertical sweeps and pillars, deck-scaled health, last-head charge and phase healing. | Check intentional lamp finishes and last-head warning at height. |
| 15 | Small enemies barely registered as hazards. | Larger silhouettes, rams and relative-speed collision checks. Projectile size was a separate concern. | Compare a parallel pass and a head-on collision. |
| 16 | Too few enemies, too many levels gained, cards felt weak. | More pressure, reduced EXP share and movement effects. Headbutt, Slingshot, Paper Plane and Free Ride added. | Time EXP per minute and identify which cards changed actual routes. |
| 17 | The stomp was slow and snapped downward during ascent. | Eased pitch arc, accelerating dive and fading pace after contact. | Compare identical climbs. Check descent time and continuity on landing. |

## Speedometer review

**2027-01-01 · Project owner · [[Testing Log#QA-001 · Speedometer owner playtest|QA-001]]**

> The update worked as intended, fixing the speedometer, but I will say that I reached FTL in level one just by sticking around for a while and in under two minutes, we can worry about fixing that later.

The owner also found that abundant, similarly rewarding anchors made the choice of where to swing feel inconsequential. Sustained swinging could build substantial speed with little route planning. This is a player observation. The contribution of individual mechanics has not been isolated.

**Disposition** · Keep the current display. Defer tuning under [[Bugs and Issues#BAL-001]]. No corrective mechanic has been selected.

## Interpreting the feedback

The requested outcomes guide design. Specific numbers, warnings, encounter scheduling and other implementation choices remain tunable. Earlier figures such as a 2.8 s dive from 150 m describe a prior problem. Do not use them as current benchmarks.

[[Changelog]] · [[Movement System]] · [[Boss Encounters]] · [[Enemy System]] · [[Card System]]
