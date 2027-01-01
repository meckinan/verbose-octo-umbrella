---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Boss Encounters

Every third stage is a boss arena. Hook points surround a central fight. Smaller enemies sustain EXP and multiplier. Current bosses scale base health by (1 + 0.9 × completed cycles) × (1 + health factor × permanent card copies). The starting gun counts. Values below precede scaling.

## The Lighthouse · stage 3

Break eight lamps around a 430 m tower before attacking the eye. Each lamp has 150 HP. Indirect damage applies at 35% and cannot remove the final point. The source checks the shot damage type for the finishing hit. The exposed eye has 1,400 HP. Each held copy adds 6% to the health factor.

Beams sweep vertically. Predictive pillars punish a straight flight path at any altitude. Break a lamp to remove its beam. **Check** whether the objective is clear before incidental damage weakens all the lamps.

## The Conga Line · stage 6

Ten segments at 220 base HP each. Chase and swing around the line. The last head grows, refills and accelerates. Its stationary shake warns of a charge toward the projected player position. Turn after the aim locks and attack during the vulnerability following a miss. Health factor per copy is 11%.

**Check** charge readability with a moving camera and the recovery window with the shotgun.

## The Dealer · stage 9

4,000 base core HP and four rotating 130 HP aces. Find gaps, follow the blink, evade the card fan and rise over the floor wave. At 75%, 50% and 25% remaining health the Dealer plays temporary enemy cards and redeals shields. Health factor per copy is 20%.

**Check** temporary effects clear after victory. The next cycle increases health and attack pace. See [[Open Design Questions]] for the run ending.

Phase events can restore a heart. See [[Run Structure and Progression]] for gates. Source · `bosses.js`, `arena.js`, `view/bossview.js`, `config.js`.
