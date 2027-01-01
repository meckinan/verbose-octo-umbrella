---
reviewed: 2027-01-01
---

# Game Design Document

## The run

Swing through a timed, open course. Build SPEED by chaining releases, dashes and landings. Kill enemies to bank EXP. Cash out when ready, pick a card and use it to reach a new line. Every third stage is a boss. Fly through a reward gate to continue. Death resets the run.

## System index

| Design question | Authoritative detail |
|---|---|
| What can I do with the base kit? | [[Controls and Input]] · [[Movement System]] · [[Hookshot System]] |
| What is rewarded or carried over? | [[Speed and Momentum]] · [[Run Structure and Progression]] |
| How do levels support creative routing? | [[Level Design]] |
| How does combat work in motion? | [[Combat and Weapons]] · [[Player Health and Damage]] |
| What threatens the player? | [[Enemy System]] · [[Enemy Catalogue]] · [[Boss Encounters]] |
| How do builds diverge? | [[Card System]] · [[Card Catalogue]] |
| What must stay readable? | [[Art Direction]] · [[Visual Effects]] · [[UI and HUD]] · [[Audio and Music]] |

## How to read the notes

[[Project Vision]] holds established design commitments. System notes describe the supplied build. All numeric tuning is provisional. An implementation in code can still need a design decision.

- **Implementation** · `present` means identified in source. Mark future changes planned, proposed or experimental as appropriate.
- **Playtest** · `pending` means the current behavior still needs a recorded check. Link the relevant [[Testing Log]] entry before marking a specific result verified.
- **History** · [[Playtest History]] separates owner feedback from implementation choices. [[Open Design Questions]] holds unresolved decisions. Keep rejected options in [[Decision Log]] with reasons.

When changing behavior, update its system note and [[Changelog]]. Reference shared values in [[Gameplay Configuration]] and avoid copying whole rule sets into the dashboard.
