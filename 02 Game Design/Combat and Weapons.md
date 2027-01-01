---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Combat and Weapons

**Goal** · Let players keep attacking while they swing, dive or change direction. Change owned guns from the pause menu.

| Weapon | Firing and recovery | Movement interaction |
|---|---|---|
| One-handed Pump Shotgun | Starting weapon. Three shells, nine pellets per shot, 0.3 s minimum gap. Narrow spread and damage falloff favor close passes. Hold left after a shot to spin one shell back in. R lowers the gun and pumps per missing shell. Idle reload can start with two missing. | Time a reload across a swing. Extra copies add aerial recoil. Reload cards can reflect rounds or cut nearby enemies. |
| Sniper Rifle | Acquire through cards. Hold left on foot to zoom and press right to shoot. Left in the air starts an assisted quickscope. Piercing shot, 120 base damage and 0.85 s bolt cycle. | Kills leave temporary hook points. Airborne quickscope also applies off the rope. |

Player shots resolve against enemy shapes and the world. Use a stomp to stun an armored target or pass behind it. Stunned targets take ×1.5 damage. Card effects can change a volley, impact, kill or reload. A direct hit matters for the Lighthouse lamps.

**Check** · Empty the shotgun during a swing, interrupt a spin with another shot and switch weapons. Compare scoped right-click with hook input when airborne.

Source · `weapons.js`, `combat.js`, `sim.js` · [[Card Catalogue]] · [[Enemy Catalogue]] · [[Controls and Input]]
