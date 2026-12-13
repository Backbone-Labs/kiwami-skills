# Mix buses and ducking

## Trigger
Balancing simultaneous gameplay, dialogue, ambience, music, and UI stems; wiring pause/underwater/low-health mix states; enforcing voice budgets and loudness targets; or fixing mobile/Safari audio playback.

## Trap
Running all sounds flat into a single destination gain causes muddy masking, master bus clipping during intense combat, abrupt voice cutoffs (audible clicks) when voice caps hit, and silent broken audio on iOS Safari or after backgrounding a browser tab.

## Proven Mechanism
1. **Canonical bus hierarchy & priority (`kiwami/audio`):** Route every cue to one of the six `AUDIO_BUSES` with built-in priority weights (`PRIORITY_MUSIC` 100, `PRIORITY_DIALOGUE` 95, `PRIORITY_UI` 90, `PRIORITY_HERO` 80, `PRIORITY_FOLEY` 50, `PRIORITY_AMBIENCE` 30). Control mix balance per bus via `setBusGainDb` / `setBusMuted` with ramped transitions (`0.02 s`) rather than hacking individual cue gains.
2. **Priority-based sidechain ducking (`duckingRules`):** Use `DEFAULT_DUCKING_RULES` (or custom `registerDuckingRule` entries) so high-priority stems carve space cleanly and recover before the next cue:
   - `dialogue_ducks_music` (`-6 dB`, `60 ms` attack, `200 ms` hold, `450 ms` release, `-36 dB` threshold) and `dialogue_ducks_ambience` (`-5 dB`).
   - `hero_ducks_music` / `hero_ducks_ambience` (`-4 dB`, `30 ms` attack, `100 ms` hold, `300–350 ms` release, `-12 dB` threshold).
3. **Mix snapshots & adaptive music:**
   - Use `BUILTIN_MIX_SNAPSHOTS` (`gameplay`, `pause`, `inventory`, `underwater`, `low_health`, `cutscene`) with `engine.pushSnapshot('pause')` / `engine.popSnapshot()`. `pause` smoothly low-passes world buses (`1000–2400 Hz`) and attenuates `-6` to `-12 dB` while leaving `ui` crisp at `0 dB` / `20000 Hz`.
   - Drive vertical music intensity with `engine.playAdaptiveMusic(...)` and `engine.setMusicStems(weights, fadeSeconds)` so stems stay phase-locked across state transitions.
4. **Click-free voice stealing & virtualization:** Enforce `maxVoices` (`DEFAULT_VOICE_LIMIT` `32`, scaled per device tier) and optional `busMaxVoices` with `stealPolicy: 'stealQuietest'` and `voiceStealFade` (`25 ms`). Keep `virtualizationEnabled: true` so out-of-range or overflow loops drop DSP nodes while advancing `virtualPhase`, re-entering smoothly with `2 m` / `3 dB` hysteresis (`DEFAULT_VIRTUAL_HYSTERESIS`).
5. **Headroom, loudness & mobile Web Audio lifecycle:**
   - Preserve `DEFAULT_HEADROOM_DB` (`-6 dB`) and `DEFAULT_LIMITER_THRESHOLD_DB` (`-1 dB`) on the master chain. Measure final bounces with FFmpeg `ebur128=peak=true` targeting `-16` to `-12 LUFS` integrated, `≤ -1.0 dBTP` true peak, and `≥ 10 dB` crest factor.
   - Keep `autoUnlock` enabled (`bindGestureUnlock` on `pointerup`, `touchend`, `click`, `keydown`) and `attachLifecycleListeners` active so `visibilitychange` suspends on tab hide, resumes on return, and recovers cleanly from iOS Safari `interrupted` state. Surface `getPlaybackStatus()` (`'on' | 'off' | 'blocked'`) only when unlock is blocked.

## Hard Proof Gate
- **Loudness & headroom receipt:** Post-encode FFmpeg `ebur128=peak=true` reports `-16` to `-12 LUFS`, true peak `≤ -1.0 dBTP`, crest `≥ 10 dB`, and zero digital clipping across peak action.
- **Ducking & snapshot proof:** Triggering `dialogue` or `hero` cues measurably ducks `music`/`ambience` and recovers cleanly; `pushSnapshot('pause')` / `popSnapshot()` low-passes world buses while `ui` stays full-bandwidth with zero clicks.
- **Stress & mobile lifecycle proof:** Spawning `> maxVoices` triggers `stealQuietest` / virtualization with zero pops (`getStats()` confirms bounded active voices); first user gesture unlocks on desktop Chrome and mobile Safari, and tab-hide/resume restores loops in phase without stuck silence.

## Evidence
`engine/web/src/audio/{core,dynamics,snapshots,units}.ts` and `engine/web/blocks/audio/{index,tuning}.ts` implement the 6-bus priority graph, `DEFAULT_DUCKING_RULES`, `BUILTIN_MIX_SNAPSHOTS`, `25 ms` steal fades, phase-preserving voice virtualization, `-6 dB` headroom / `-1 dB` limiter, and iOS/Safari unlock + lifecycle handling. Full-mix bounce trials validated post-AAC `ebur128` compliance (`-14.0 LUFS`, `≤ -1.6 dBTP`, `13.9–15.7 dB` crest).
