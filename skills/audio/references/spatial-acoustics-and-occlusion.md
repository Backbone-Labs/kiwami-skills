# Spatial acoustics and occlusion

## Trigger
Placing 3D sound emitters in a world, implementing wall/terrain occlusion, authoring indoor/outdoor reverb zones, or baking room impulse responses at Gate 4.

## Trap
Using flat distance volume rolloff with no HRTF panning, air absorption, or occlusion makes sounds behind thick walls sound dry and inches away. Snapping filter cutoffs or swapping reverb buffers abruptly on frame boundaries introduces audible zipper noise and clicks; double-spatializing one source corrupts ITD/ILD cues.

## Proven Mechanism
1. **3D HRTF positioning, cones & air absorption (`kiwami/audio`):**
   - Sync the listener every tick from the active camera (`audio.syncListener(camera, dt)` in `createGameAudio`, or `engine.setListener({ position, forward, up })` + `engine.step(seconds(dt))`).
   - Attach moving sources via `audio.attachEmitter(object3d, { cue, loop, cone })` or fire world one-shots via `audio.playAt(pos, cue)`. Use `spatial3d(pos, { panningModel: 'HRTF', refDistance, maxDistance, rolloff, attenuationCurve, spreadRadius, coneInnerAngle, coneOuterAngle, coneOuterGain, airAbsorption })` for explicit control.
   - Keep air absorption enabled (`startDistance` ~`5–12 m`, `minCutoff` `1800–2400 Hz`) so distant sources naturally lose high frequencies; use `spreadRadius` (`1.5 m` default) so very close sources do not collapse into a harsh single-ear point. Never stack two spatializers on the same voice.
2. **Physics raycast occlusion (`connectPhysicsOcclusion`):**
   - Wire `audio.connectPhysicsOcclusion(physicsWorld)` (or `engine.setOcclusionSolver(solver, { maxQueriesPerSecond, ramp })`) to trace listener-to-emitter visibility at a bounded rate (`12–24 Hz`).
   - Separate direct **obstruction** (`obstructedCutoffHz` ~`900–3200 Hz` low-pass + gain drop on the dry path) from enclosed **occlusion** (`occludedCutoffHz` ~`900 Hz` on the wet path) so occluded sources still bleed plausibly through doorways and room reverb. For wide apertures, cast 4 transverse offset rays alongside the center ray for smooth partial visibility.
3. **Acoustic reverb zones & `pyroomacoustics` RIRs:**
   - Map level spaces to `BUILTIN_AUDIO_ZONES` (`open_forest`, `dense_canopy`, `wood_cabin`, `cave`, `underwater`) or custom `AudioZoneDefinition` presets via `audio.addZone(bounds, preset)` / `engine.registerZone` + `engine.setActiveZone(id, fade)`.
   - For bespoke architectural spaces, bake RIRs offline with [pyroomacoustics](https://github.com/LCAV/pyroomacoustics): compute wall absorption via `e_abs, max_order = pra.inverse_sabine(rt60, room_dim)`, build `pra.ShoeBox(room_dim, fs=48000, materials=pra.Material(e_abs), max_order=max_order)` (or `Room.from_corners`), call `add_source(...)`, `add_microphone(...)`, and `compute_rir()`. Trim duplicate direct-path spikes and normalize wet sends consistently across rooms.
4. **Zipper-free parameter ramping:** Always slew occlusion cutoffs (`0.04–0.12 s`), listener updates (`0.01 s`), and zone crossfades (`0.5–0.75 s`) through Web Audio `AudioParam` ramps (`cancelAndHoldAtTime` + linear/exponential ramp). Never reset active convolution buffers mid-stream.

## Hard Proof Gate
- **Directional & mono-compat check:** Orbiting a 3D emitter 360° around the listener produces smooth left/right/front/back HRTF localization, accurate cone attenuation behind directional emitters, and clean mono fold-down without phase cancellation.
- **Occlusion A/B proof:** Moving a solid occluder between listener and emitter drops high-frequency energy (`cutoff` ramps smoothly to `obstructedCutoffHz` / `occludedCutoffHz`) with zero zipper clicks and restores cleanly on line-of-sight return.
- **Zone transition proof:** Crossing an indoor/outdoor or cave portal crossfades reverb decay, wet gain, and ambience cutoff smoothly over `zoneFadeSeconds` with zero pops or double-direct echoes.

## Evidence
`engine/web/blocks/audio/index.ts` and `engine/web/src/audio/{spatial,zones,core}.ts` implement `spatial3d`, HRTF cones, air absorption, `connectPhysicsOcclusion`, `BUILTIN_AUDIO_ZONES`, and ramped `AudioParam` updates; multi-room raycast acoustic trials verified 5-ray aperture bleed, material-keyed transmission, and continuous multi-room IR crossfades (`< 0.15 ms/frame` CPU); `LCAV/pyroomacoustics` provides C++ hybrid ISM/ray-traced RIRs.
