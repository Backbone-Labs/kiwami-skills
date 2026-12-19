---
name: audio
description: Use when hits sound weightless, cues are masked or missing, emitters don't sit in space, music doesn't react, or mobile audio stays silent. Wires gameplay feedback at Stage 1 and finishes spatial acoustics and the live mix at Stage 3, in a sound identity that fits the game's style.
---

# Audio (Stage 1 feedback, Stage 3 acoustics & mix)

## Establish the reference

Listen to 2–3 reference clips from shipped games (or film) in the target style and genre: approach, contact, room changes, decay, how loud the UI is against the world. Use [reference-forensics](../reference-forensics/SKILL.md) only when a timing or spectral cue is disputed. Check the [Atlas](https://kiwami-studio.pages.dev/atlas) for tools, verifying each installs before you depend on it. Open only the reference that matches the task.

## Stage 1 · Make actions audible

Trigger movement, hits, hazards and UI cues on the simulation tick that
changes state. Play it with sound on. Check feedback priority,
variant shuffle, pitch and gain jitter, cooldowns and first-gesture unlock
on desktop and mobile Safari.

Use [SFX synthesis and layering](references/sfx-synthesis-and-layering.md)
to build the dry sources.

- **Do not use AI SFX generation models**: they sound smeared, inconsistent, and hollow. Instead, check owned packs first (`assets` CLI) or fetch verified free/CC0 recorded sound packs, index them into a local project sound library, and drive them **procedurally** (layered transients/bodies/tails, shuffle-bag variants, pitch/gain/filter RTPCs, and real-time modulation). Record provenance, license, and required notices.
- Use CPU DSP / `AudioWorkletProcessor` synthesis for coherent sub weight, wind, wakes, scrape texture, continuous procedural effects, and surgical EQ. Use measured or synthesized diffuse impulse responses for reverb tails. Remove direct sound and early arrivals already rendered by the engine.
- Listen to each stem. Reject ringing, repetitive or noisy takes. Align phase,
  trim loop joins and retain the dry sources and control data for revision.

## Stage 3 · Connect physics to sound

Once geometry and staging settle, check [spatial acoustics and occlusion](references/spatial-acoustics-and-occlusion.md).

`await game.audio.use()` returns an `AudioEngine`; standalone games call
`createAudioEngine()`. Load cues before play and unlock from a gesture. In
standalone games, call `engine.step(dt)` each frame with elapsed seconds (a
plain number). The `environment` block wires `createGameAudio()` (all from
`kiwami-studio/audio`) with `connectGeometry(root)` and `syncListener(camera, dt)`.

- With `createGameAudio()`, call `await audio.connectGeometry(root, surface)`; for a bare engine, call
  `engine.setAcoustics(await RaycastAcoustics.create(triangles))` (on `createGameAudio()` this is `audio.engine.setAcoustics`). Tag opaque world triangles by material.
  Use `invalidate(updatedTriangles)` after structural changes. Check aperture
  bleed, reflected direction on head turns and the old room's fading tail.
  Reserve zones for levels without acoustic geometry.
- Update listener and source poses each frame. Set a `wakeCue` on the moving voice for a closest-approach wake
  alongside continuous HRTF and resampling Doppler. Check a slow overtake too.
- Load independent on-load, off-load and idle recordings with measured periods
  as a `vehicle` bank. Drive `engine.setVehicle(voiceId, controls)` from load and rate. Solo intake and
  exhaust, then sweep through coast, shift, boost and limiter transitions.
- Send contacts to `PhysicsFoleyRouter`. Give each material three transient
  tiers, a body, close debris and a mono bass take. Select the transient by
  normal approach speed and scale gain by impulse. Update air and scrape
  loops from force, slip and rotation. Release each body when motion ends.

Use [mix buses and ducking](references/mix-buses-and-ducking.md) for the final mix.

- Group rival loops by emitter ID. Check importance ranks before HDR. Supply
  peak-relative RMS bins and an active range for loud cues. Check that the
  pack recovers during decay and speech, music and UI stay outside the window.
- Test dialogue ducking, pause and resume, adaptive music stems, voice
  overflow and recovery after an interrupted browser session.

## Listening: the real proof, both stages

Bounce each stem and the runtime mix after every change. Have an audio-capable
reviewer listen directly to the files, using `read_file` where supported.
Compare at matched loudness in stereo and mono. Ask for direction, event order,
masked cues and timestamped defects. Fix the responsible layer and repeat
until the listener signs off. If listening is unavailable, mark QA incomplete.

Meters are guidance: roughly −16 to −12 LUFS integrated, ≤ −1 dBTP, and
bass mono-compatible for the full mix. Check underruns,
seams and frame cost during live play. Meters and spectrograms cannot approve
the sound.
