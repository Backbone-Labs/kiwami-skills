---
name: rigging-and-animation
description: Use when feet skate, poses deform badly, motion has no weight, arcs or overlap, or viewmodels and props pop between hands. Uses, extends or replaces the stock Kiwami rig and animates characters, viewmodels, vehicles and articulated props in clay at Stage 2, including mesh swaps, retargeting, foot-locking and deformation checks.
---

# Rigging and animation (Stage 2: Clay form)

Most slices never need custom rigging. **Use the stock rig and replace meshes, not skeletons.** Judge deformation and motion in neutral clay (`?view=clay`) at gameplay distance, in any style: if joints collapse or contacts float in clay, shaders make it louder.

## 1. Start from the stock character

- The installed `character` block's `createPlayerCharacter` wraps `spawnCharacter` + `bindPlayerControls` (`kiwami-studio/character`): a full ALS body skeleton with locomotion, overlays, `third-person` / `fps-viewmodel` / `true-first-person` modes, and FPS arms. Start there in Stage 1 and keep it until a replacement is clearly better.
- Swap meshes through the block's slot hooks (`onModelReady`, `equipment`) or `createEquipment`; tune viewmodel feel with `presentation` overrides instead of forking the SDK.
- Lower-level APIs when needed: `createCharacter`, `createCharacterAnimation`, `probeFoot`, `ContactIK`, `rigBonesFromModel`, `extendCharacterGltfLoader`, `createViewmodelPresentation`.

## 2. When you do replace or add a rig

- **Reference motion first:** 2–3 clips of the target game or real motion; measure contacts and timing with [reference-forensics](../reference-forensics/SKILL.md) only if a cue is disputed.
- **Open bind pose:** relaxed A-pose with natural digit spacing and good edge loops at high-range joints. Validate names, handedness, rest axes, uniform scale and inverse bind matrices on import.
- **Blender for the heavy lifting:** weights, control rigs, mocap/BVH retargeting and baking via the `blender-character-rigging` / `blender-animation` skills where available.
- **Attachments:** fit armor and gear in rest pose, then transfer weights from the body and test extreme poses.
- **Choreography:** multi-track camera/reload curves can be authored in Theatre.js and played from the game clock (see [WebGPU notes](../make-game/references/threejs-webgpu-and-streaming-traps.md)).
- **Rig-safe optimization:** `gltf-transform optimize in.glb out.glb --flatten false --join false --simplify false --prune false --compress meshopt`, then check bone names and sockets survived.
- **Contact-locked handoffs:** approach → contact → load → release → settle; lock palms in prop space while held.

## 3. Proof: look and play

Never judge from the gameplay camera alone: also look from front, side and top, in an isolation mode (arms/weapon/body hidden as needed), and at quarter speed. Build a debug camera rather than bending gameplay framing to show off an asset. Run the [playtest](../playtest/SKILL.md) loop: play the animation in clay at gameplay distance and close up beside reference clips (extreme poses, locomotion loop, held contacts, full mechanical travel), name the weakest moment, and fix it. Then play the character yourself: foot slide, popping loops and floating grips show up in motion.

## 4. On-demand references (one hop)

| Trigger | Read |
|---|---|
| First-person arms, grips, wrist continuity, viewmodel framing | [FPS viewmodel rigs](references/fps-viewmodel.md) |
| Full-body skeletons, mocap retargeting, root motion, foot-locking | [Biped locomotion and retargeting](references/biped-locomotion-and-retargeting.md) |
| Vehicles, weapons, doors, mechanical pivots, travel sweeps | [Mechanical and prop rigs](references/mechanical-and-prop-rigs.md) |
| Writing skinning / IK / twist code yourself | [Engine-level skinning & IK](references/engine-skinning-and-ik.md) |
