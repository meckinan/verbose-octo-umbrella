---
implementation: present
playtest: pending
reviewed: 2027-01-01
---

# Audio and Music

**Current priority** · Review music first. Earlier feedback deferred weapon and damage sounds. The supplied build already contains music and gameplay effects.

- `synth.js` defines procedural samples, loops and musical layers. `view/sound.js` schedules playback, handles positional cues and mixes gameplay events.
- A layered breakbeat grows with SPEED. Bosses have a distinct selection and minimum intensity. The transition lowers intensity.
- Wind, rope, firing, hit and encounter cues share the mix. Settings expose separate music and effects levels.

## Listening pass

Compare title, first launch, sustained high speed, warp and a boss. Check that the charge warning remains audible, mute music and effects individually, then pause and resume. Record the browser and any startup restrictions. No listening test was performed in this documentation pass.

Keep authorship and rights separate from playback findings. See [[Asset and License Register]], [[AI Usage Register]] and [[Testing Log]].
