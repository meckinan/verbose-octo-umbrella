---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Player Health and Damage

**Goal** · Damage threatens the run while leaving the player able to steer.

- Start with five hearts. An accepted damaging hit removes one heart, grants 1.5 s of invulnerability, reduces meter and halves the temporary kill stack. Zero hearts ends the run.
- A ram or flying into an enemy can cost a heart. Low relative-speed contact with a companion-speed enemy can register as a bump. Some cards change collision outcomes.
- Crowd control removes 0.18 meter and gives 1.6 s of protection against another control effect. Jam disables dash for 3.5 s. Gum disables extra jumps for 6 s only if owned. Weight attempts a forced stomp. These effects target options while preserving motion.
- The transition into a normal stage heals up to two hearts. Entering a boss adds up to nine, capped at maximum. Phase events can restore one. The Heal gate fills health or adds one maximum heart first if already full.
- Overtime drains hearts at five-second intervals. Death leads to the run summary and restart.

**Check** · Compare gum with and without an extra jump, an attack from behind at matched speed and a direct ram. Record hearts, meter and velocity separately.

Source · `sim.js`, `enemies.js`, `run.js`, `bosses.js` · [[Enemy System]] · [[Run Structure and Progression]]
