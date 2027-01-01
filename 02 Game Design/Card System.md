---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Card System

**Design** · Cards give the player new ways to travel. A kill can leave an anchor, a reload can protect a line and recoil can turn a wall into a launch point.

## Earn and spend

Start with the shotgun. Kills fill the EXP bar. The first threshold is 100, then each threshold grows by ×1.2. Excess EXP rolls forward and ready choices stack. Q pauses play and the clock. Choose one card from three, one each from Destruction, Speed and Weapon. Closing preserves an unspent offer.

The revision 16 target was roughly one-third of earlier EXP **per minute**. Code multiplies base enemy EXP by stage worth (0.85, 0.60, 0.50, then 0.45), one-third, the player multiplier and enemy EXP modifiers. Boss EXP uses the share and multipliers without stage worth. Spawn density and skill affect the realized rate. Time the result before adjusting it.

## Selection rules

| Tier | Starting weight | Change |
|---|---:|---|
| 3 | 10 | Highest initial weight |
| 2 | 5 | Intermediate |
| 1 | 1.4 | Add 1.1 per defeated boss |

Weights apply per eligible card. Maxed stacks are excluded. Shotgun copies are withheld until three draft picks. Previous offers get ×0.15, boss-unlocked cards ×2 and one-use cards ×0.7. Unlocks enter the pool after the required wins. Tier 1 starts rarest and can become common in long runs.

One-use cards enter an ordered list. F consumes the first and 2–5 select later positions. Consuming removes that entry. Five definitions are expendable. Permanent stacks are recalculated as the deck grows.

Source · `cards.js`, `sim.js`, `view/cards.js` · [[Card Catalogue]] · [[Enemy System]] · [[Run Structure and Progression]]
