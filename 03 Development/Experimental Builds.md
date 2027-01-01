# Experimental Builds

**B4 · Awaiting owner playtest**

[Play SSSWING-B4.html](../Game/Experimental/SSSWING-B4.html) · [Compare SSSWING-Stable.html](../Game/Stable/SSSWING-Stable.html)

If Obsidian opens a preview, double-click the HTML file in File Explorer under `Game/Experimental`. B4 runs locally without a server.

## B4 · Anchor routing

Can you spot a gold anchor one swing ahead and choose a different route without losing the freedom to explore?

1. Play the defaults first. B4 removes 15% of anchors and makes 10% of the remaining anchors gold. Release on the upswing for the strongest boost. A depleted point still works as a standard anchor for eight seconds.
2. Press **F2**. Note the seed, change only **Density** from 85% to 100% and choose **Apply & replay**. This keeps the map seed and the B4 mechanics. Reloading the page resets the settings.
3. Compare route choices, missed grabs and recovery after a fall. Use the stable file above to compare the original mechanics separately.

## Evidence and feedback

| Check | Result |
|---|---|
| Simulations | Density and gold counts passed across 27 stages. The scripted first course reached the exit. See [[Testing Log#B4 anchor experiment]]. |
| Browser | Patch could not launch a browser in the sandbox. Rendering, F2 and performance still need a live check. |
| Owner feedback | Pending. Record the seed, settings, which route you chose and anything that felt frustrating in [[Playtest History]]. |
| Decision | Pending. Revise, approve for stable or archive. |

## Build history

The stable copy contains the milestone speedometer and original anchors. The original files remain at `Game/ssswing (2).html` and `Game/B4/index.html`. No stable release has been superseded yet. Keep rollback copies in `Game/Previous Builds` after the first approved promotion.

[[Development Workflow#Local builds]] · [[Changelog]] · [[00 Start Here]]
