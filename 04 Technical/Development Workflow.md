# Development Workflow

## Onboarding a developer
1. Get access to the repository and clone it.
2. In Obsidian, open the repository root as a vault.
3. Install any plugins yourself and create your own access keys. Plugin files are not shared.
4. Read [[00 Start Here]].

## Local builds
Keep one copy of each build. Use `Game/Stable/` for the approved version, `Game/Experimental/` for trials and `Game/Previous Builds/` for superseded stable versions. Link directly to these files from the vault.


1. Discuss the change and get owner approval before implementation. Save each experiment as a standalone HTML file in Game/Experimental with a unique name such as SSSWING-B4.html. Provide a direct local link and update [[Experimental Builds]].
2. Verify the copy and record checks in [[Testing Log]]. Keep player feedback separate in [[Playtest History]]. Record whether the owner wants revisions, approval or rejection.
3. Only after explicit promotion approval, preserve the previous stable HTML under Game/Previous Builds with a dated version name. Verify the backup, replace Game/Stable/SSSWING-Stable.html with the approved build and verify the result. Update the dashboard and [[Changelog]].
4. Keep rejected experiments separate from stable releases. Mark them archived on the dashboard. Ask before moving existing files or committing, pushing or publishing.

## Git
- Work on `main` with small commits. Use a short branch for risky experiments.
- Pull before starting; commit and push when stopping.
- Say which scene or note you are editing, to avoid conflicts.
- Conflicts: keep both versions until a human decides. Recover older versions from History.
- Before adding large binary assets, set up Git LFS.
- Use Git as the only sync method for this vault.

## Keeping evidence
The jam may ask for proof of development dates, so keep commit history and screenshots.
