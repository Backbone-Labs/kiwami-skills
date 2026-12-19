# Mix buses and ducking

## Trigger
Balancing simultaneous gameplay, dialogue, ambience, music, and UI stems; wiring pause/underwater/low-health mix states; enforcing voice budgets and loudness targets; or fixing mobile/Safari audio playback.

## Trap
Running all sounds flat into a single destination gain causes muddy masking, master bus clipping during intense combat, abrupt voice cutoffs (audible clicks) when voice caps hit, and silent broken audio on iOS Safari or after backgrounding a browser tab.

## Proven Mechanism
1. **Route cues by role.** The eight `AUDIO_BUSES` feed the master. Pair `hero` and `impacts` at hero priority, `foley` and `rivals` at foley priority. Give `ambience`, `dialogue`, `ui` and `music` their own buses. Ramp changes with `setBusGainDb` and `setBusMuted`.
   - Give related rival loops the same `emitterId`. Before HDR, `ImportanceScheduler` reserves one high and two normal ranks, filters low ranks and virtualizes overflow. Check a fast approach through a crowded scene.
   - For loud cues, supply `hdr.loudnessDb`, a peak-relative RMS `envelope` in 10 ms bins and a positive `activeRangeDb`. When the tail drops below that range it stops driving the 45 dB window. Listen for smooth recovery behind the impact. Dialogue, UI and music bypass HDR.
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

## Listening checks (numbers are guidance; ears decide)
- **Loudness & headroom:** Post-encode FFmpeg `ebur128=peak=true` reports `-16` to `-12 LUFS`, true peak `≤ -1.0 dBTP`, crest `≥ 10 dB`, and zero digital clipping across peak action.
- **Ducking & snapshot proof:** Triggering `dialogue` or `hero` cues measurably ducks `music`/`ambience` and recovers cleanly; `pushSnapshot('pause')` / `popSnapshot()` low-passes world buses while `ui` stays full-bandwidth with zero clicks.
- **Stress & mobile lifecycle proof:** Spawning `> maxVoices` triggers `stealQuietest` / virtualization with zero pops (`getStats()` confirms bounded active voices); first user gesture unlocks on desktop Chrome and mobile Safari, and tab-hide/resume restores loops in phase without stuck silence.

## Evidence
See `engine/web/src/audio/{core,mix,dynamics,snapshots,units}.ts` for priority, loudness, ducking and gain rules. Exercise overflow and active-range recovery with `engine/web/tests/studio_audio.test.mjs`.

Full-mix bounce trials met the delivery targets after AAC encoding (`-14.0 LUFS`, `≤ -1.6 dBTP`, `13.9–15.7 dB` crest).
