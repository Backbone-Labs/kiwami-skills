---
name: audio
description: Direct, synthesize, spatialize, and mix game audio at Gates 1 and 4 across any genre or art style. Use for gameplay-feedback SFX, offline DSP and neural stems, 3D spatialization, physics occlusion, reverb zones, bus ducking, loudness budgets, and mobile Web Audio unlock.
---

# Audio (Gates 1 & 4)

Treat audio as a core gameplay feedback channel, not a late polish pass. Lock responsive **gameplay-feedback cues in Gate 1** alongside movement and camera feel, then complete **spatial acoustics, occlusion, adaptive music, and final mix/loudness in Gate 4**. Works across realistic, sci-fi, arcade, stylized, and horror directions: never let harsh clipping, static loops, or broken mobile unlock undermine playability.

## 1. Strict Gate 1 vs Gate 4 responsibilities

- **Gate 1 — Gameplay-feedback audio (with feel):** Wire real audio cues to simulation events (movement, traversal, impacts, hits, pickups, hazards, state changes, UI confirms) in the same tick as gameplay state. Lock audible feedback hierarchy, anti-fatigue variation, and cross-device gesture unlock (`autoUnlock`) before signing off on feel.
- **Gate 4 — Spatial polish, acoustics & final mix:** Only after geometry and staging settle, layer 3D HRTF positioning, directional cones, air absorption, physics raycast occlusion (`connectPhysicsOcclusion`), acoustic reverb zones (`BUILTIN_AUDIO_ZONES` / `pyroomacoustics` RIRs), sidechain ducking, pause/state mix snapshots, and verified broadcast loudness.

## 2. Agent-native tool & runtime ladder

Check [Atlas](https://kiwami-studio.pages.dev/atlas) and combine offline studio CLI tools with `kiwami/audio` runtime primitives:

1. **Open-weights neural SFX stems:** Use [OpenMOSS MOSS-SoundEffect v2.0](https://huggingface.co/OpenMOSS-Team/MOSS-SoundEffect-v2.0) (`MossSoundEffectPipeline.from_pretrained("OpenMOSS-Team/MOSS-SoundEffect-v2.0")`, Apache-2.0 DiT + Flow Matching + DAC VAE + Qwen3) on GPU to generate micro-chaotic organic raw stems (mechanical grit, foliage, creatures, impacts, ambience).
2. **Offline studio DSP & mastering:** Use [Spotify Pedalboard](https://github.com/spotify/pedalboard) (`Pedalboard`, `HighpassFilter`, `LowpassFilter`, `Compressor`, `Distortion`, `Reverb`, `Convolution`, `Limiter`, `AudioFile`) in Python to carve fatiguing resonances, shape dynamics, and master stems offline without a DAW.
3. **Measured room impulse responses:** Use [pyroomacoustics](https://github.com/LCAV/pyroomacoustics) (`pra.inverse_sabine`, `pra.ShoeBox`, `pra.Material`, `add_source`, `add_microphone`, `compute_rir`) to synthesize physically grounded hybrid ISM/ray-traced RIRs from level room dimensions and wall absorption.
4. **Pure-CPU DSP & `AudioWorklet` synthesis:** Use deterministic offline Python DSP (`numpy`/`scipy`) or prewarmed 128-frame `AudioWorkletProcessor` loops for zero-dependency procedural fallbacks, sub-bass layers, wind, and continuous physics-driven excitation.
5. **Kiwami audio runtime & block:** Use `createGameAudio` (`engine/web/blocks/audio`) and `kiwami/audio` (`createAudioEngine`, `BUILTIN_AUDIO_ZONES`, `BUILTIN_MIX_SNAPSHOTS`, `DEFAULT_DUCKING_RULES`, `connectPhysicsOcclusion`, `attachEmitter`, `syncListener`, `playAt`, `addZone`, `registerCue`, `pushSnapshot`, `playAdaptiveMusic`).

## 3. Core audio invariants (any genre or style)

- **Diegetic feedback hierarchy:** Route every voice to a canonical bus (`AUDIO_BUSES`: `hero`, `foley`, `ambience`, `dialogue`, `ui`, `music`) with clear priority ordering (`music` 100, `dialogue` 95, `ui` 90, `hero` 80, `foley` 50, `ambience` 30) so critical gameplay cues always cut through background beds.
- **Zero clipping & headroom discipline:** Keep `-6 dB` bus headroom (`DEFAULT_HEADROOM_DB`) and `-1 dB` master limiting (`DEFAULT_LIMITER_THRESHOLD_DB`). Master delivered mixes to `-16` to `-12 LUFS` integrated, true peak `≤ -1.0 dBTP`, and mono-coherent bass (`< 120 Hz` L/R correlation `≥ +0.85`).
- **Anti-fatigue variation:** Never trigger an identical static one-shot repeatedly. Use multi-variant shuffle bags (`registerCue({ variants })`), micro pitch/gain jitter (`pitchJitter`, `gainJitter`), and per-cue cooldowns.
- **Single-tick AV sync & closed-loop listening:** Dispatch cues from simulation timestamps/collisions, never UI label scrapes. Verify bounces by both automated spectral/loudness analysis and direct ear audition—never ship audio deaf.
- **Seamless mobile & browser lifecycle:** Enable gesture unlock (`autoUnlock` / `bindGestureUnlock` on `pointerup`, `touchend`, `click`, `keydown`) and automatic tab-hide suspend/resume + iOS `interrupted` recovery (`attachLifecycleListeners`).

## 4. On-demand references (1 hop deep)

Load only the reference matching the active audio task:

| Trigger | Read |
|---|---|
| Designing SFX stems, transient/body/tail layering, neural + `Pedalboard` DSP chains, seamless state-driven loops, or anti-fatigue variation | [SFX synthesis and layering](references/sfx-synthesis-and-layering.md) |
| Setting up 3D HRTF attenuation, directional cones, air absorption, physics raycast occlusion, or `pyroomacoustics` / zone reverb | [Spatial acoustics and occlusion](references/spatial-acoustics-and-occlusion.md) |
| Configuring bus hierarchy, sidechain ducking, pause/state mix snapshots, voice stealing, LUFS/true-peak checks, or mobile unlock | [Mix buses and ducking](references/mix-buses-and-ducking.md) |

## 5. Gate 1 & Gate 4 exit proof

1. **Gate 1 gameplay-feedback proof:** Replay the deterministic gameplay trace with live audio enabled; verify every core action, hit, hazard, and UI confirm fires on the exact simulation tick with variant/pitch variation, zero clipping, and clean first-gesture unlock on desktop and mobile Safari.
2. **Gate 4 spatial & final-mix proof:** Present rendered stereo + mono-sum bounces audited by both ear and automated metrics (`ebur128` `-16..-12 LUFS`, `≤ -1.0 dBTP`, `< 120 Hz` correlation `≥ +0.85`), occluded vs. unobstructed A/B checks, acoustic zone transitions without clicks, and pause-snapshot/ducking verification.
