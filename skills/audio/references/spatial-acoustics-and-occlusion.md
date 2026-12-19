# Spatial acoustics and occlusion

## Trigger
Placing 3D sound emitters in a world, implementing wall/terrain occlusion, authoring indoor/outdoor reverb zones, or baking room impulse responses at Stage 3.

## Trap
Using flat distance volume rolloff with no HRTF panning, air absorption, or occlusion makes sounds behind thick walls sound dry and inches away. Snapping filter cutoffs or swapping reverb buffers abruptly on frame boundaries introduces audible zipper noise and clicks; double-spatializing one source corrupts ITD/ILD cues.

## Proven Mechanism
1. **3D HRTF positioning, cones & air absorption (`kiwami-studio/audio`):**
   - Sync the listener every tick from the active camera (`audio.syncListener(camera, dt)` in `createGameAudio`, or `engine.setListener({ position, forward, up })` + `engine.step(dt)` (plain seconds)).
   - Attach moving sources via `audio.attachEmitter(object3d, { cue, loop, cone })` or fire world one-shots via `audio.playAt(pos, cue)`. Use `spatial3d(pos, { panningModel: 'HRTF', refDistance, maxDistance, rolloff, attenuationCurve, spreadRadius, coneInnerAngle, coneOuterAngle, coneOuterGain, airAbsorption })` for explicit control.
   - Tune air absorption and spread from the reference and scene scale. Never stack two spatializers on the same voice. Update poses every tick for HRTF and resampling Doppler. Set `motion.wakeCue` for a predicted closest-approach wake. Compare a fast pass with a slow overtake and a teleport.
2. **Use geometry first.** Call `await audio.connectGeometry(root, surface)` in the block or `engine.setAcoustics(await RaycastAcoustics.create(triangles))` directly. Exclude open foliage and decoration with `userData.acousticOpaque = false`. Tag opaque triangles with absorption at 1 and 4 kHz, scattering, transmission and cutoff. Call `invalidate(updatedTriangles)` when geometry changes.
   - Check the five-ray aperture across a doorway. Direct sound should darken while reflections remain audible. Turn in place to check lateral taps and move a source while the listener stands still. Walk between rooms and listen for the old diffuse tail underneath the new one.
   - Without acoustic geometry, use `audio.connectPhysicsOcclusion(physicsWorld)` or a bounded `engine.setOcclusionSolver` for visibility.
3. **Fallback zones and diffuse responses.**
   - Map level spaces to `BUILTIN_AUDIO_ZONES` (`open_forest`, `dense_canopy`, `wood_cabin`, `cave`, `underwater`) or custom `AudioZoneDefinition` presets via `audio.addZone(bounds, preset)` / `engine.registerZone` + `engine.setActiveZone(id, fade)`.
   - For bespoke architectural spaces, bake RIRs offline with [pyroomacoustics](https://github.com/LCAV/pyroomacoustics): compute wall absorption via `e_abs, max_order = pra.inverse_sabine(rt60, room_dim)`, build `pra.ShoeBox(room_dim, fs=48000, materials=pra.Material(e_abs), max_order=max_order)` (or `Room.from_corners`), call `add_source(...)`, `add_microphone(...)`, and `compute_rir()`. Trim the direct sound and any early arrivals already modeled by the engine and normalize wet sends consistently across rooms.
4. **Zipper-free parameter ramping:** Always slew occlusion cutoffs (`0.04–0.12 s`), listener updates (`0.01 s`), and zone crossfades (`0.5–0.75 s`) through Web Audio `AudioParam` ramps (`cancelAndHoldAtTime` + linear/exponential ramp). Never reset active convolution buffers mid-stream.

## Listening checks (numbers are guidance; ears decide)
- **Directional & mono-compat check:** Orbiting a 3D emitter 360° around the listener produces smooth left/right/front/back HRTF localization, accurate cone attenuation behind directional emitters, and clean mono fold-down without phase cancellation.
- **Occlusion A/B proof:** Moving a solid occluder between listener and emitter drops high-frequency energy (`cutoff` ramps smoothly to `obstructedCutoffHz` / `occludedCutoffHz`) with zero zipper clicks and restores cleanly on line-of-sight return.
- **Zone transition proof:** Crossing an indoor/outdoor or cave portal crossfades reverb decay, wet gain, and ambience cutoff smoothly over `zoneFadeSeconds` with zero pops or double-direct echoes.

## Evidence
See `engine/web/blocks/audio/index.ts` and `engine/web/src/audio/{acoustics,motion,spatial,zones}.ts`. Check ray visibility, listener sleep and closest approach in `engine/web/tests/studio_audio.test.mjs`.

Multi-room trials verified five-ray aperture bleed, material-dependent transmission and continuous room transitions. Combined traversal, reduction and source queries stayed below 0.15 ms per frame during the measured run.
