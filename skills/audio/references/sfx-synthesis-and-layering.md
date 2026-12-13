# SFX synthesis and layering

## Trigger
Authoring gameplay one-shots, impacts, weapons, UI cues, or continuous state-driven loops (engines, wind, machinery, magic, ambience) at Gate 1 or refining raw stems at Gate 4.

## Trap
Shipping single-layer oscillator beeps, unedited neural generations with metallic pipe ringing or 2–5 kHz buzz, or raw loops cut at non-zero phase creates instant listening fatigue, audible clicks at loop boundaries, and hollow "toy" impacts that vanish in mono.

## Proven Mechanism
1. **Separate attack, body and tail.** Match transient length, resonance and decay to the reference and the materials. Solo the dry layers, then check the sum in mono.
   - For collisions, feed both entities and materials, normal approach speed (`normalSpeed`), impulse, normal force, slip speed and position to `PhysicsFoleyRouter`. Each material bank has slow, medium and fast transient choices, a resonant body, close debris and a rationed mono LFE layer. Keep the room tail on a separate send.
   - Feed continuous motion to the router. Sweep from air turbulence into scrape with normal force times slip speed, vary rotation and release each body when motion ends.
2. **Hybrid neural + offline DSP pipeline:**
   - Generate micro-chaotic organic raw takes with [OpenMOSS MOSS-SoundEffect v2.0](https://huggingface.co/OpenMOSS-Team/MOSS-SoundEffect-v2.0) (`MossSoundEffectPipeline.from_pretrained("OpenMOSS-Team/MOSS-SoundEffect-v2.0")`, `pipe(prompt=..., seconds=..., num_inference_steps=100, cfg_scale=4.0)`, `pipe.save_audio(...)`) across multiple seeds; log prompt and seed per take.
   - Sculpt and master offline with [Spotify Pedalboard](https://github.com/spotify/pedalboard) (`Pedalboard([HighpassFilter(...), Compressor(...), Distortion(...), LowpassFilter(...), Limiter(...)])` with `pedalboard.io.AudioFile`) to high-pass DC rumble, notch resonances identified by listening and measurement, and tame peaks.
   - Use pure-CPU Python DSP (`numpy`/`scipy`) or prewarmed 128-frame `AudioWorkletProcessor` loops as the zero-dependency fallback and for sub-bass, wind, and physics-coupled layers.
3. **Click-free continuous loops & RTPC control:** Build seamless loops via lag-aligned time-domain crossfades (`cos(πu/2)` tail + `sin(πu/2)` head) or continuous phase integration in a worklet. Drive continuous pitch, filter, and gain from gameplay state via `kiwami-studio/audio` RTPC bindings (`rtpcPitch`, `rtpcCutoff`, `rtpcGainDb`, `engine.setParam`, `engine.setVoiceRtpc`) rather than restarting buffers.
4. **Anti-fatigue variation (`kiwami-studio/audio`):** Register ≥ 3–4 takes per repeated cue (`engine.registerCue({ id, bus, variants, pitchJitter: pitchJitterSemitones(semitones(0.8)), gainJitter: gainJitter(decibels(1.5)), cooldown })`). `AudioEngine` uses a no-immediate-repeat shuffle bag automatically.
5. **Pitch-synchronous playback.** Tag idle, on-load and off-load recordings with measured periods. Supply a `GranularVehicleWorklet` exhaust bank and optional intake bank. Drive `setVehicle(voiceId, controls)` with rate, load and idle. Solo each bank, then listen through acceleration, coast, shift, boost, limiter and throttle blips for buzz or load steps.

## Hard Proof Gate
- **Loop & edit hygiene:** Decoded loop wrap first/second differences stay below the interior `p99` derivative distribution (zero audible clicks or seams); zero DC offset; `< 120 Hz` stereo correlation `≥ +0.85`.
- **Spectral & ear check:** Audition every isolated stem and final bounce directly alongside Welch spectrogram / waveform inspection; reject unintended ringing or harsh buzz against the chosen reference; true peak `≤ -1.0 dBTP`.
- **Anti-fatigue check:** Firing the same cue 10× consecutively produces distinct shuffle-bag variants with bounded pitch/gain jitter and zero machine-gun repetition.

## Evidence
See `engine/web/src/audio/{core,vehicle,foley}.ts` for shuffle bags, period tracks and contact routing. Check overlap-add and load transitions in `engine/web/tests/studio_audio.test.mjs`, then audition the rendered sweep.

Direct audition caught synthetic buzz, ringing tails and loop clicks that spectrograms missed. The revised stems combined local generation, surgical EQ, damped impacts and phase-aligned equal-power loop joins.
