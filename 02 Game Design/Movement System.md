---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Movement System

**Design goal** · Turn a mistake into another route. Overshoot an anchor, curve down, dash across the slope and use touchdown to set up the next swing.

## Base movement

Run, jump and steer in the air. Ground motion follows gentle slopes and launches from crests. A head-on wall hit can send velocity up the wall. The map edge bends the heading inward. Voluntary braking and the end-of-level transition are distinct from impact penalties.

## Stomp

Press C or Ctrl in the air. The dive releases the rope and curves from the current pitch toward about 30° below horizontal. Hold for about 50°. The turn eases in and out. W leans into the dive, directional input steers and E changes heading and pace. A held hook request can retry after landing.

The extra dive pace builds during descent and fades after contact. Touchdown redirects falling motion along the ground and stuns targets within a base 24 m radius for 2.6 s. Revision 17 replaced the abrupt reversal at the top of a rising swing. See [[Playtest History]].

## Timing and chaining

| Action | Implementation |
|---|---|
| Dash | E uses one base charge with a 1.5 s cooldown. Aim can pitch a forward dash. |
| Perfect landing | After at least 0.28 s airborne, press Space within 130 ms before or 100 ms after contact. Two presses within 380 ms suppress the bonus. |
| Missed timing | No bonus. Preserve travel along the ground. |
| Perfect stomp | The speed reward uses a base factor of 1.8 multiplied by 1 + min(1.5, drop in metres / 250). This resolves an earlier open implementation question. |
| Card interactions | Meteor launches from a stomp. Skipping Stone redirects a perfect landing. Cat Feet changes the timing window. See [[Card Catalogue]]. |

**Check** · Compare rising and falling starts, taps and holds, a mid-dive dash and a missed landing on a slope. Watch the horizon and speedometer through touchdown.

Source · `player.js`, `sim.js`, `config.js` · [[Hookshot System]] · [[Speed and Momentum]] · [[Controls and Input]]
