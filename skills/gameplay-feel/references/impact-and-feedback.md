# Impact and feedback

## Trigger
Hits, landings, shots, or collisions feel weightless and disconnected, or continuous screen shake and flash spam obscure the next decision and trigger motion sickness.

## Trap
Applying white-noise random offsets to the camera every frame, firing VFX and audio on different ticks from physics impulses, or pausing input capture during hitstop produces chaotic, nauseating, unresponsive combat and traversal.

## Proven Mechanism
1. **Hitstop / freeze-frame discipline:** Pause only the colliding entities' animation and velocity integration for `30–80 ms` (light/medium) or `80–140 ms` (heavy) on decisive impacts. Keep camera springs, particles, audio, and **input buffering** live during hitstop so queued follow-up inputs never drop.
2. **Trauma-squared camera shake & directional kick:** Accumulate clamped `trauma ∈ [0, 1]` that decays linearly over time, drive smooth low-frequency noise (Perlin/simplex, never white noise) scaled by `shake = trauma²`, and layer a directional recoil or landing impulse spring (`zeta ∈ [0.7, 0.9]`) that settles cleanly back to aim. Gate continuous buffeting strictly to peak overload or contact and fade it to `0` at steady cruise.
3. **Anticipation, impact & follow-through:** Give heavy actions a crisp wind-up silhouette or audio charge and a damped follow-through settle without delaying frame-1 responsiveness on movement or defensive cancels.
4. **Single-tick multi-sensory lock & reduced-motion safety:** Trigger visual flash/deform, camera kick, spatial audio onset (`kiwami-studio/audio`), and HUD/reticle response from one monotonic simulation event serial (`±1` frame sync). Under `prefers-reduced-motion: reduce`, clamp or disable camera shake and FOV pulses while keeping audio, reticle ticks, and hitstop/color-flash feedback intact.

## Hard Proof Gate
- Replay a deterministic impact trace (landing, hit/fire, wall scrape, steady cruise) logging physics event serials, camera offset, FOV, audio trigger timestamp, and buffered inputs.
- Assert `≤ 1` frame skew between physics impulse, camera kick, and audio trigger; `0` dropped inputs during hitstop; `< 0.05°` residual shake at steady cruise; and `0` camera shake amplitude under `prefers-reduced-motion: reduce`.

## Evidence
Driving presentation springs, particle bursts, and spatial audio onsets from a single monotonic physics event serial eliminated double-dipped landing drops and audio-visual desync, while gating buffeting to peak contact kept high-speed sightlines legible.
