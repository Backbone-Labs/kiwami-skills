# Camera systems

## Trigger
The camera clips through walls, whips around corners, obscures upcoming decisions, stretches first-person arms, or causes nausea during fast turns and landings.

## Trap
Parenting the camera rigidly to the body or using raw per-frame `lerp(a, b, k)` ties damping to refresh rate, stores spring energy when compressed against a wall (causing snap-back whips), and tilts the horizon until players lose spatial orientation.

## Proven Mechanism
1. **Frame-rate-independent damped tracking:** Drive camera follow, look-ahead velocity lead, and FOV recovery with exponential decay (`1 - exp(-dt / tau)`) or critically damped springs (`smoothDamp`, `zeta ≈ 1`) evaluated on fixed ticks or interpolated poses — never raw `lerp(a, b, k)`.
2. **3rd-person boom & fast-in / slow-out collision:** Use `createThirdPersonCamera` (`kiwami-studio/character`) or a `world.sweepSphere` trace from the character pivot (`pivotHeight`, `shoulderOffset`, crouch-scaled pivot) to the composed camera pose. Resolve collision **fast-in** (immediate or high-stiffness pull-in so the near plane never enters geometry) and recover **slow-out** through a damped spring with zero stored overshoot once the obstacle clears.
3. **1st-person eye height & dual projection:** Lock the world camera to measured standing/crouched eye heights and keep headbob subtle and toggleable (disabled under `prefers-reduced-motion`). Use `player.setMode("fps-viewmodel")` (`kiwami-studio/character`) to render arms and held gear in an independent `viewmodelFov` layer so wide `worldFov` settings never stretch hands or clip weapons into walls.
4. **Chase & high-speed vehicle framing:** Follow a smoothed horizon, layer bounded longitudinal lag on surge/braking and lateral lead into turns, expand horizontal FOV smoothly with speed or boost (recovering via a damped spring), and bound horizon roll (`≤ 5–10°` on vehicles, `0°` on foot) so distant apexes remain legible.

## Hard Proof Gate
- Replay a deterministic input trace through a tight wall scrape, a crest/jump landing, and a high-speed turn at `60 Hz` and `120 Hz`.
- Assert `0` near-plane geometry intersections, monotonic slow-out boom recovery (`≤ 2%` overshoot), steady-cruise angular jitter `< 0.05°`, and clear first-cue sightline plates in headless Playwright captures.

## Evidence
Reading uninterpolated fixed-step physics from a 60 Hz chase camera produced a 10 Hz sawtooth jitter until render interpolation and damped springs were introduced; sphere-swept boom traces with fast-in/slow-out recovery eliminated corner clipping and snap-back whips.
