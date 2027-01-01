---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Hookshot System

**Goal** · Let players turn vertical space into speed, including when they miss the intended line.

1. Hold right mouse or Shift. The hook looks for a node near the reticle, then a surface along the aim direction. Holding allows retries.
2. The hook travels to the target. Rope tension eases in. A moving anchor can carry the player and a steep drop can become a forward swing.
3. Release or jump off. The standard release check awards a boost after more than 0.22 s attached, above 20 m/s, with upward velocity between 12% and 94% of world speed. A missed bonus leaves the swing usable.
4. Reattach, dash or curve into a stomp. Check that a close pass by a structure preserves a viable line.

## Reach and alternatives

Base reach is 135 m plus 0.55 times world speed, scaled by hook-range upgrades. Base travel speed is 620 m/s. Swift Hook extends reach and adds pull. Slingshot sends the player through an anchor. Free Ride attaches to enemies and Skyhook supplies an anchor in open air. Echo and other effects create temporary points. See [[Card Catalogue]].

The sniper uses right mouse to fire while scoped on foot. See [[Combat and Weapons]]. Test release, target death and reacquisition at extreme speed.

Source · `player.js`, `world.js`, `cards.js` · [[Movement System]] · [[Level Design]] · [[Visual Effects]]
