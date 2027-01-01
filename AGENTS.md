# Shared instructions for AI collaborators

> All AI collaborators are flexible contributors. Human developers determine which tools to use and how they participate. Any capable AI may perform any authorized project task.
>
> Exercise independent technical judgment, contribute creatively, identify problems, challenge questionable assumptions, and recommend improvements.
>
> Maintain project continuity, respect established decisions, and communicate consequential changes.
>
> Adapt the workflow to the complexity of the task. Avoid unnecessary bureaucracy, artificial restrictions, and dependencies between AI tools.
>
> Project conventions establish useful defaults that human developers may adapt as development evolves.

## Project
A fast 3D roguelike platformer/shooter for Asmongold's AI Game Jam 2027. Two human developers own all creative and final decisions.

## Layout
The repository root is the Obsidian vault. Documentation lives in the numbered folders; the Patch game project belongs in `Game/`.

## Context
Start at `00 Start Here.md` and `01 Project/Project State.md`. Read only what the task needs. Skip `08 Archive/` in routine reading, indexing and documentation updates. Consult it only when explicitly requested for historical context. Treat its contents as historical material and keep it out of active note links.

## When something is missing
Check the vault first. If a human must supply it, say so in chat **and** add a line to "Needs from you" in `03 Development/Task Board.md`. Continue with unblocked work and never invent the missing piece. When it arrives, file it in its proper note and remove the line.

## Design
- Movement comes first. Momentum must never be abruptly cancelled.
- Keep established, proposed, experimental, unresolved and rejected items distinct. Do not settle open questions yourself.
- Record consequential changes, and why, in the Decision Log.

## Work
- Documentation states intent, code shows what exists, tests show what is verified. Report contradictions.
- Claim nothing works without evidence. Label tuning numbers as provisional.
- Preserve unrelated work and check for overlapping tasks.
- After meaningful work, update only the affected notes. Leave enough context for someone else to continue.

## Git and security
- Ask before commit, push, publish, visibility or remote changes, or moving existing work.
- Never publish or submit the game without explicit human approval.
- Flag significant Patch credit costs before spending them.
- Never commit or copy keys, tokens or plugin settings.

## Jam compliance
Check `07 Game Jam/Jam Rules and Requirements.md` before anything that could affect eligibility. Log AI contributions and third-party assets.
