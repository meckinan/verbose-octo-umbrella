---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Visual Effects

**Priority** · Preserve the strong sense of speed while keeping a target and the next route readable together.

| Layer | Treatment in source | Review |
|---|---|---|
| Ground and sky | Radial blur from travel direction, speed lines, bloom and dither | Test a high-speed direction change for legibility |
| Enemies and shots | Selective sharpness and enemy edge glow | Check airborne targets against bright sky and red backgrounds |
| Hook targets | High sharpness mask for anchors and their glow | Track a distant point through a swing |
| Trees, arches and buildings | Distance-dependent masking allows close scenery to streak past | Compare a near miss with a far approach |
| Camera | FOV widens smoothly with SPEED and respects a configurable base | Check scoped transitions and cresting a stomp |

The scene alpha channel carries the sharpness mask. The post-process shortens the blur path for protected pixels and limits bleeding into adjacent pixels. This is how the build addresses revision 12. Confirm the result visually before changing global blur.

Source · `view/materials.js`, `view/post.js`, `view/view.js`, `speed.js` · [[Art Direction]] · [[Testing Log]]
