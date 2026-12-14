# Locomotion and controls

## Trigger
Movement feels floaty, icy, or sluggish; players miss ledge jumps by a frame, snag on doorway or ceiling corners, or experience inconsistent handling across refresh rates and input devices.

## Trap
Symmetric linear acceleration, strict `grounded`-only jump checks, and variable-`dt` integration create mushy stops, eaten inputs at ledge edges, and refresh-rate-dependent jump arcs. Hardcoding DOM key listeners breaks Pointer Lock recovery, gamepad sticks, and touch parity.

## Proven Mechanism
1. **Fixed-step simulation with asymmetric accel/decel:** Step `createCharacterBody` (`kiwami-studio/physics`) or rigid/support dynamics at a fixed tick (`60–120 Hz`). Tune sharper deceleration and turn-around than initial acceleration, and use a distinct, lower air-control acceleration so ground movement stops crisply while aerial arcs preserve momentum.
2. **Coyote time, input buffering & variable jump arc:** Permit jumps for `80–150 ms` after leaving a ledge (`sinceGround <= coyoteTime`), buffer jump and action presses `80–150 ms` before landing or recovery ends, cut upward velocity (or raise gravity) on early jump release, and reduce gravity briefly near the apex (`|vy| ≈ 0`) for readable air control.
3. **Corner correction, mantle clearance & turn-in-place:** Nudge capsules laterally around grazing ceiling or step corners instead of dead-stopping; gate climbs with `mantle` (`kiwami-studio/physics`) raycast + `sweepCapsule` headroom checks. On foot, decouple camera yaw from body heading so small aim shifts turn in place before triggering full-body pivots.
4. **Priority-stacked multi-device input:** Wire all actions through `createEnhancedInput` (`kiwami-studio/input`) with priority `mappingContext`s (`PRIORITY_ON_FOOT`, `PRIORITY_VEHICLE`, `PRIORITY_PAUSE`), radial `deadZone` + `responseCurve` stick modifiers, seamless Pointer Lock (`attachKeyboardMouseAdapter`), `createGamepadAdapter`, and `createTouchInputSurface`.

## Hard Proof Gate
- Replay a deterministic trace exercising 0→max accel, full-speed reversal, late ledge jump (inside coyote window), pre-landing buffered jump, short-hop vs full-hold jump apex, and mantle clearance at `60 Hz` and `120 Hz`.
- Assert `≤ 1` tick input-to-motion latency, `< 2%` jump-apex and stopping-distance variance across display rates, `100%` coyote/buffer execution inside the window, and clean Pointer Lock acquire/release on click and Escape.

## Evidence
Pairing fixed-step integration with a 120 ms coyote window and 100 ms pre-landing jump buffer eliminated "eaten jump" reports and refresh-rate jump-height drift between 120 Hz desktop and 60 Hz mobile runs.
