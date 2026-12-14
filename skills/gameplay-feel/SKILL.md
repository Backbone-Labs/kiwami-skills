---
name: gameplay-feel
description: Tune 3Cs (Character, Controls, Camera), responsiveness, and impact feedback in a Gate 1 graybox. Use when movement feels floaty or sluggish, camera framing or collision fights the player, or hits lack weight.
---

# Gameplay feel & 3Cs (Gate 1)

Lock real-time control, physical weight, camera readability, and impact feedback in pure metric graybox before art enters the pipeline. Grounded in the three pillars of game feel (real-time control, simulated space, and polish): if movement or camera framing fights the player in clay, visual detail will only mask a structural defect.

## 1. Decouple simulation from presentation

- **Fixed-step physics + interpolated render:** Run movement, support forces, and collision integration on a fixed clock (`60–120 Hz`) and interpolate render poses and camera targets (`lerp(prev, cur, alpha)`, shortest-arc for angles). Reading uninterpolated physics poses across `60/120/144 Hz` displays introduces frame-beating sawtooth jitter.
- **Lock the camera first to tune body weight:** Establish acceleration, braking, traction, jump/hover arcs, and contact impulses with the camera locked before layering camera lag, FOV response, or recoil.
- **One physical stroke per event:** The physics solver owns travel, suspension compression, and physical shunts. Advance presentation springs once per fixed tick from physical state — never stack a duplicate scripted visual drop or impulse on top of a real collision.
- **Use verified Kiwami runtime primitives:** Build on `kiwami-studio/physics` (`createPhysicsWorld`, `createCharacterBody`, `mantle`, `ground`), `kiwami-studio/input` (`createEnhancedInput`, `mappingContext`, adapters, touch), and `kiwami-studio/character` (`createCharacter`, `createThirdPersonCamera`, `CharacterAnimState`, `ViewmodelEquipment`, `createViewmodelPresentation`, `probeFoot`) instead of ad-hoc DOM listeners or fragile custom ray hacks.

## 2. Core responsiveness & feel invariants

- **Grounded control & camera design:** Before designing or modifying controls, aiming, or camera targeting for a genre, research how shipped PC (Mouse+Keyboard) and Gamepad games solve it—innovating is welcome, guessing in a vacuum (like letting WASD override mouse look/aim or breaking seamless Pointer Lock on click) is not.
- **Frame-1 response:** Every player input must produce a readable reaction (velocity change, pose shift, reticle tick, or audio onset) within `≤ 1` fixed tick (`< 100 ms` end-to-end). Never gate movement or defensive cancels behind an uninterruptible animation wind-up.
- **Forgiving intent windows:** Combine coyote time (`80–150 ms`), pre-landing/pre-recovery input buffering (`80–150 ms`), and corner-correction nudges so clear player intent beats pixel-edge pedantry.
- **Sightline-preserving polish:** Gate camera shake, buffeting, and FOV kicks strictly to high-energy events (peak load, impact, boost); fade buffeting to `0` at steady cruise. Respect `prefers-reduced-motion` by clamping or disabling camera shake and FOV pulses without sacrificing gameplay feedback.
- **Multi-device parity:** Route keyboard + seamless Pointer Lock (`attachKeyboardMouseAdapter`), gamepad (`createGamepadAdapter`), and touch (`createTouchInputSurface`) through priority-stacked `mappingContext`s (`PRIORITY_ON_FOOT`, `PRIORITY_VEHICLE`, `PRIORITY_PAUSE`).

## 3. On-demand references (1 hop deep)

Load only the reference matching the active 3Cs problem:

| Trigger | Read |
|---|---|
| 3rd-person boom collision, 1st-person eye/viewmodel framing, chase/vehicle lag, FOV, or horizon roll | [Camera systems](references/camera-systems.md) |
| Floaty or sluggish movement, accel/decel curves, jump arcs, buffering, coyote time, or device parity | [Locomotion and controls](references/locomotion-and-controls.md) |
| Weightless hits, hitstop, recoil curves, trauma shake, audio/visual desync, or motion sickness | [Impact and feedback](references/impact-and-feedback.md) |

## 4. Gate 1 feel exit proof

Deliver all four checks before advancing to Gate 2:

1. **Multi-rate deterministic trace:** Replay a seeded fixed-step input trace (acceleration, full reversal, crest/jump, landing, tight turn, wall/obstacle contact) at `60 Hz` and `120 Hz`. Log body, supports, inputs, and camera on one clock; assert frame-rate-invariant trajectories, time-to-peak, and settle time (`< 5%` variance).
2. **Isolated channel verification:** Toggle body motion, camera lag, FOV expansion, and shake independently in the harness. Assert `0` near-plane wall clipping, `0` residual steady-cruise shake (`< 0.05°`), and unobstructed sightlines on every decision beat.
3. **Input, accessibility & device proof:** Verify buffered/coyote windows, clean Pointer Lock acquire/release, `prefers-reduced-motion` clamp, and zero console/WebGPU errors via headless Playwright captures plus a live human feel pass.
4. **Frozen handoff:** Locked locomotion/physics tuning, camera framing and collision envelope, and deterministic bot trace.
