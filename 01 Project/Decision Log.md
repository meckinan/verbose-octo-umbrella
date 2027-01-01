# Decision Log

| Date | Decision | Reason | Consequences |
|---|---|---|---|
| 2027-01-01 | Separate experimental, stable and previous builds | Owner requested direct local playtesting and approval before promotion | See [[Experimental Builds]] and [[Development Workflow]]. B4 remains experimental. |
| 2027-01-01 | The repository root is the Obsidian vault, with the game in `Game/` | One shared history for docs and code | Subject to Patch compatibility ([[Technical Architecture]]) |
| 2027-01-01 | Use the supplied SSSWING build through revision 17 as the documentation baseline | Owner confirmed the revisions are already present | Record code behavior separately from design intent and playtesting. See [[Project State]] and [[Playtest History]]. |
| 2027-01-01 | Convert internal SPEED only for display | Make progress legible without changing movement or restricting speedruns | Use [[UI and HUD#Speedometer]] and tune from timed runs. |
| 2027-01-01 | Keep historical source documents outside active navigation | Owner wants optional historical context without routine AI reads | Active notes must stand on their own. Use [[Development Journal]] for the handoff. |
