# Engine-level skinning & IK (only if you are extending the engine)

## Trigger
The stock rig and `ContactIK` genuinely cannot express what the game needs, and you are writing skinning, IK or twist-distribution code yourself.

## Trap
Writing dual-quaternion skinning shaders or analytic IK mid-game is a rabbit hole. Confirm the SDK (`kiwami-studio/character`) and Blender (`blender-character-rigging` skill) can't do it first.

## Proven Mechanism
- **Geodesic skin weights:** Weld coincident UV-seam positions before seeding weights by geodesic distance through connected surface topology, blocking shortcuts across touching digits or limbs. Cap at `≤ 4` nonnegative normalized influences per vertex and keep crisp peak ownership per segment (over-blurred weights turn digits into soft tubes even under DQS).
- **WebGPU TSL dual-quaternion skinning (DQS):** For rigid and twist-heavy joints (forearms, shoulders, hips), compute skin transforms relative to bind (`world * boneInverse`), align each quaternion pair to the dominant real hemisphere (`dot >= 0`), blend both halves, normalize by the real norm, orthogonalize the dual part along the real part, and transform `positionLocal`, `normalLocal`, and `tangentLocal`. Reject unbaked shear or non-uniform scale.
- **Analytic two-bone IK & swing-twist:** Solve limb IK in sphere-intersection form (`x = (a² − b² + d²) / (2d)`), clamp unreachable spans, retain a continuous pole vector near extension, and log residuals. Decompose swing and axial twist (`2 * atan2(q_axis, q.w)`), distribute twist progressively along the twist chain without double-applying at the distal joint, and sweep across the quaternion sign boundary.
- **Contact-locked handoffs:** Mark `approach → first contact → load transfer → release → settle`. Constrain full palm frames (position + normal) in prop space during holds and carry measured hand velocity across release.

## Proof
Clay playback of extreme poses (fist, spread, max forearm twist, deep crouch) at gameplay and close-up angles, looked at frame by frame for collapse, candy-wrapping and pops across the quaternion sign boundary.
