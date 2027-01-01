# Future Patch.gg Tool Testing

**Deferred · 2027-01-01** — Revisit during polish once a specific gameplay or production problem is clear. No tools selected or trials started. Compare the current implementation with two candidates where useful. Keeping the existing approach is a valid outcome.

## Candidate comparisons

| Question | Candidates | What to compare |
|---|---|---|
| Can players recognize a charged anchor one swing ahead? | Current Three.js prototype when available, Game VFX, adapted Elemental Abilities effects | Correct choices against sky and scenery, false grabs, frame time |
| Can we simplify a distant anchor without losing its silhouette? | Existing geometry, Blender Geometry Nodes, Blender Game Optimization | Recognition at speed, draw calls, production time |
| Can we reproduce targeting problems efficiently? | Local replay and counters, Patch CLI preview and event tracing | Reproduction steps, missing events, time to diagnose |

## How to compare

Use the same build, seed, route, camera and resolution. Change one thing at a time. Include a fast pass with blur and a missed swing. Record the tools and versions, setup time, costs, dependencies, licensing, before-and-after evidence and player preference. Check whether a local export still works independently.

Record completed trials in [[Patch and Blender Workflow]]. Log adopted assets and AI contributions in [[Asset and License Register]] and [[AI Usage Register]]. See [[Idea Bank#IDEA-009]] for the proposed anchor experiment.
