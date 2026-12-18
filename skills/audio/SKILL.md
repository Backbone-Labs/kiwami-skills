---
name: audio
description: Wire gameplay feedback at Gate 1 and finish spatial acoustics and the live mix at Gate 4. Use for SFX, moving emitters, occlusion, adaptive music, mobile unlock or masked cues.
---

# Audio (Gates 1 & 4)

## Establish the reference

Start each game with fresh [reference forensics](../reference-forensics/SKILL.md).
Choose permitted examples from its genre and a representative gameplay trace.
Mark approach, contact, load changes, room boundaries and decay. Measure timing,
spectral balance, modulation, crest and room decay. Derive filter bands, distances
and decay targets from those examples and the scene scale.

Check the [Atlas](https://kiwami-studio.pages.dev/atlas) for tools. Open only
the reference that matches the task.

## Gate 1 · Make actions audible

Trigger movement, hits, hazards and UI cues on the simulation tick that
changes state. Replay the trace with sound on. Check feedback priority,
variant shuffle, pitch and gain jitter, cooldowns and first-gesture unlock
on desktop and mobile Safari.

Use [SFX synthesis and layering](references/sfx-synthesis-and-layering.md)
to build the dry sources.

- **Do not use AI SFX generation models** — they sound smeared, inconsistent, and hollow. Instead, check owned packs first (`assets` CLI) or fetch verified free/CC0 recorded sound packs, index them into a local project sound library, and drive them **procedurally** (layered transients/bodies/tails, shuffle-bag variants, pitch/gain/filter RTPCs, and real-time modulation). Record provenance, license, and required notices.
- Use CPU DSP / `AudioWorkletProcessor` synthesis for coherent sub weight, wind, wakes, scrape texture, continuous procedural effects, and surgical EQ. Generate diffuse impulse responses with pyroomacoustics. Remove direct sound and early arrivals already rendered by the engine.
- Listen to each stem. Reject ringing, repetitive or noisy takes. Align phase,
  trim loop joins and retain the dry sources and control data for revision.

## Gate 4 · Connect physics to sound

Once geometry and staging settle, check [spatial acoustics and occlusion](references/spatial-acoustics-and-occlusion.md).

Use `await game.audio.use()` or standalone `createAudioEngine()`.
Load cues before play and unlock from a gesture. In standalone games,
call `audio.step(seconds(dt))` each frame with elapsed seconds. The audio
block pairs `createGameAudio()` with `connectGeometry(root)` and `syncListener(camera, dt)`.

- Call `audio.setAcoustics(await RaycastAcoustics.create(triangles))`. Tag opaque world triangles by material.
  Use `invalidate(updatedTriangles)` after structural changes. Check aperture
  bleed, reflected direction on head turns and the old room's fading tail.
  Reserve zones for levels without acoustic geometry.
- Update listener and source poses each frame. Use `motion.wakeCue` for a closest-approach wake
  alongside continuous HRTF and resampling Doppler. Check a slow overtake too.
- Load independent on-load, off-load and idle recordings with measured periods
  as a `vehicle` bank. Drive `setVehicle` from load and rate. Solo intake and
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

## Listening gate for both stages

Bounce each stem and the runtime mix after every change. Have an audio-capable
reviewer listen directly to the files, using `read_file` where supported.
Compare at matched loudness in stereo and mono. Ask for direction, event order,
masked cues and timestamped defects. Fix the responsible layer and repeat
until the listener signs off. If listening is unavailable, mark QA incomplete.

Measure the decoded delivery too. Target −16 to −12 LUFS integrated,
≤ −1 dBTP and bass correlation ≥ +0.85 for the full mix. Check underruns,
seams and frame cost during live play. Meters and spectrograms cannot approve
the sound.
