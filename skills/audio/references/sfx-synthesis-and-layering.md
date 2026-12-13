# SFX synthesis and layering

## Trigger
Authoring gameplay one-shots, impacts, weapons, UI cues, or continuous state-driven loops (engines, wind, machinery, magic, ambience) at Gate 1 or refining raw stems at Gate 4.

## Trap
Shipping single-layer oscillator beeps, unedited neural generations with metallic pipe ringing or 2–5 kHz buzz, or raw loops cut at non-zero phase creates instant listening fatigue, audible clicks at loop boundaries, and hollow "toy" impacts that vanish in mono.

## Proven Mechanism
1. **Three-layer event architecture:** Separate impactful events into three inspectable layers before summing:
   - **Transient (attack):** Tight 10–30 ms physical snap or contact click that establishes timing and material hardness.
   - **Body (weight & character):** Mono-coherent low-end mass thump (`25–130 Hz`) plus damped mid-band deformation or resonant timbre. Keep dry structural decay `< 95 ms` above `1.2 kHz` so impacts punch without hollow bell ringing before room reverb is added.
   - **Tail (surface & air):** Gritty debris, air release, or surface scatter keyed to the struck material.
2. **Hybrid neural + offline DSP pipeline:**
   - Generate micro-chaotic organic raw takes with [OpenMOSS MOSS-SoundEffect v2.0](https://huggingface.co/OpenMOSS-Team/MOSS-SoundEffect-v2.0) (`MossSoundEffectPipeline.from_pretrained("OpenMOSS-Team/MOSS-SoundEffect-v2.0")`, `pipe(prompt=..., seconds=..., num_inference_steps=100, cfg_scale=4.0)`, `pipe.save_audio(...)`) across multiple seeds; log prompt and seed per take.
   - Sculpt and master offline with [Spotify Pedalboard](https://github.com/spotify/pedalboard) (`Pedalboard([HighpassFilter(...), Compressor(...), Distortion(...), LowpassFilter(...), Limiter(...)])` with `pedalboard.io.AudioFile`) to high-pass DC rumble, notch fatiguing `2–5 kHz` harshness, and tame peaks.
   - Use pure-CPU Python DSP (`numpy`/`scipy`) or prewarmed 128-frame `AudioWorkletProcessor` loops as the zero-dependency fallback and for sub-bass, wind, and physics-coupled layers.
3. **Click-free continuous loops & RTPC control:** Build seamless loops via lag-aligned time-domain crossfades (`cos(πu/2)` tail + `sin(πu/2)` head) or continuous phase integration in a worklet. Drive continuous pitch, filter, and gain from gameplay state via `kiwami/audio` RTPC bindings (`rtpcPitch`, `rtpcCutoff`, `rtpcGainDb`, `engine.setParam`, `engine.setVoiceRtpc`) rather than restarting buffers.
4. **Anti-fatigue variation (`kiwami/audio`):** Register ≥ 3–4 takes per repeated cue (`engine.registerCue({ id, bus, variants, pitchJitter: pitchJitterSemitones(semitones(0.8)), gainJitter: gainJitter(decibels(1.5)), cooldown })`). `AudioEngine` uses a no-immediate-repeat shuffle bag automatically.

## Hard Proof Gate
- **Loop & edit hygiene:** Decoded loop wrap first/second differences stay below the interior `p99` derivative distribution (zero audible clicks or seams); zero DC offset; `< 120 Hz` stereo correlation `≥ +0.85`.
- **Spectral & ear check:** Audition every isolated stem and final bounce directly alongside Welch spectrogram / waveform inspection; reject ringing `> 95 ms` on dry impacts or harsh `2–5 kHz` buzz spikes; true peak `≤ -1.0 dBTP`.
- **Anti-fatigue check:** Firing the same cue 10× consecutively produces distinct shuffle-bag variants with bounded pitch/gain jitter and zero machine-gun repetition.

## Evidence
Controlled stem-authoring and closed-loop listening trials proved that pairing Apache-2.0 `MOSS-SoundEffect v2.0` organic stems with `Pedalboard` surgical EQ, damped 3-layer impacts, lag-aligned equal-power loop splices, and direct ear audition eliminated synthetic buzz, ringing metal tails, and loop clicks that spectrogram-only passes missed (`-14.0 LUFS`, `-1.6 to -2.3 dBTP`, `+0.96` bass correlation). `engine/web/src/audio/core.ts` implements shuffle-bag variant pools, `rtpc*` smoothing, and `pitchJitter`/`gainJitter`.
