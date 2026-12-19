---
name: gameplay-feel
description: Use when movement feels floaty, sluggish or slippery, the camera fights the player, or hits lack weight. Tunes the 3Cs (Character, Controls, Camera), responsiveness and impact feedback in the Stage 1 clay blockout.
---

# Gameplay feel & 3Cs (Stage 1: Clay blockout & feel)

Lock control, weight, camera readability and impact feedback in clay before art enters. Game feel is real-time control, simulated space, and polish: if movement or camera fights the player in clay, detail only hides it.

## 1. Start from the stock character, then tune

- **Use what the templates ship:** the installed `character` block's `createPlayerCharacter` wraps `spawnCharacter` + `bindPlayerControls` (`kiwami-studio/character`), giving TPP / FPP / true-FP modes, mouse/keyboard with Pointer Lock, gamepad and touch out of the box. Tune it before building anything custom.
- **Lower-level pieces when you need them:** `kiwami-studio/physics` (`createPhysicsWorld`, `createCharacterBody`, `mantle`, `ground`), `kiwami-studio/input` (`createEnhancedInput`, `mappingContext`, `PRIORITY_ON_FOOT`/`PRIORITY_VEHICLE`/`PRIORITY_PAUSE`, `attachKeyboardMouseAdapter`, `createGamepadAdapter`, `createTouchInputSurface`), and `createThirdPersonCamera`, `probeFoot` from `kiwami-studio/character`. Read their source before guessing options.
- **Reference clips first:** watch 2–3 clips of the target game's jump, turn, stop, camera-against-wall and hit. Feel is matched against those, not invented.

## 2. Craft invariants

- **Fixed-step sim, interpolated render:** integrate movement on a fixed tick and interpolate render poses and camera targets; uninterpolated poses jitter on 60/120/144 Hz displays.
- **Lock the camera first** to tune body weight (accel, braking, traction, jump arcs), then layer camera lag, FOV response and recoil.
- **One physical stroke per event:** physics owns travel and impulses; presentation springs read physical state. Never stack a scripted visual drop on a real collision.
- **Frame-1 response:** every input produces a readable reaction within one tick. Never gate movement or defensive cancels behind uninterruptible wind-ups.
- **Forgiving intent:** coyote time and input buffering (~80–150 ms) plus corner correction, so clear intent beats pixel pedantry.
- **Sightline-preserving polish:** shake, buffeting and FOV kicks only on high-energy events; nothing at steady cruise. Respect `prefers-reduced-motion`.
- **Research controls per genre:** check how shipped PC and gamepad games solve aiming, camera and movement before changing them (e.g. WASD must not override mouse look; clicking must not break Pointer Lock).

## 3. Proof: play it

Run the [playtest](../playtest/SKILL.md) loop. Play it yourself on mouse/keyboard and gamepad (and touch if targeted), at 60 Hz and a high-refresh display if available. Record a short screen capture of jump, stop, turn, camera against a wall, and a hit, and compare it beside the reference clip. Feel defects you notice in your own run are the bar; numbers in the `debug-hud` are diagnostics.

## 4. On-demand references (one hop)

| Trigger | Read |
|---|---|
| 3rd-person boom collision, 1st-person framing, chase/vehicle lag, FOV, horizon roll | [Camera systems](references/camera-systems.md) |
| Floaty or sluggish movement, accel curves, jump arcs, buffering, coyote time, device parity | [Locomotion and controls](references/locomotion-and-controls.md) |
| Weightless hits, hitstop, recoil, trauma shake, A/V desync, motion sickness | [Impact and feedback](references/impact-and-feedback.md) |
