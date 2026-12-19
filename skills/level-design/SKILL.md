---
name: level-design
description: Use when a space reads as a box courtyard, corridor grid or flat plane, has no landmark or sightline, gets the player lost, or feels the wrong scale. Composes and blocks out playable 3D spaces camera-first in clay at Stage 1, for any genre or art direction, covering key views, flow, terrain and interiors.
---

# Level design (Stage 1: Clay blockout & feel)

A level is a **place the player reads through a camera**, not a floor plan. Great spaces are authored from the player's privileged views and silhouettes, then sanity-checked from above, never the other way round. Block in pure neutral clay (`?view=clay`) or flat value until the composition reads; no materials or mood light yet.

## 1. Start from references and the camera

0. **Design the world's ordinary working day first:** who used this space, for what, and why it is shaped this way. Then let the player repurpose it. Write it in two or three sentences.
1. Open `refs/` (built at Stage 0, see [art-direction](../art-direction/SKILL.md)). Pick 3–5 frames that show the *spaces* you want: how the shipped game, film, or photo frames arrival, reveal, climb, choke, and overlook.
2. Lock the player camera first (eye or boom height, FOV, follow distance). Without a camera you cannot judge a space.
3. For each key moment, **compose the in-game frame to match the reference composition**: horizon line, where the landmark sits, foreground/midground/background layers, leading lines into the goal, negative space. Block masses until your clay snap reads like the reference's value structure.
4. Only then connect those frames into a route.

## 2. Spatial craft (the heart of the skill)

- **Privileged perspective:** show the problem before the player commits; reveal the goal from a vantage, then make them earn it.
- **Compression → release:** tight, low, dark passages pay off into wide, bright overlooks. Alternate tension and rest.
- **Landmarks & leading lines:** one dominant silhouette per area for orientation; ledges, light, paths, and contrast pull the eye to the way forward.
- **Figure-ground & affordance language:** walkable vs. climbable vs. blocked must read by shape and value alone in clay.
- **Organic is allowed and often right.** Ruins lean, settle, break and overgrow; paths follow landform; terraces step into slope; verticality and off-axis placement are normal. Do not force orthogonal rooms on a jungle, a cliff, or a cave. A box courtyard is a failure of composition, not a safe default.
- **Break the diagram:** no symmetric, evenly spaced or ring layouts, and no paired identical things. Real places (and good stylized ones) have hierarchy, clustering, drift and accidents.
- **Richness from topology and change of scale, not footprint:** loops, levels, thresholds and big-to-small transitions make a place rich; inflating its area does not. Take dimensions from precedent plans and frame the play area with cheap approach and horizon massing.
- **Built to the frame edge:** everything the camera can see is built, never black boxes or empty void behind the play area. For each key frame, write one line for what continues past each edge and behind the camera, and why it's there.
- **Real terrain data first for outdoor worlds:** for any natural landscape (mountains, coastal cliffs, valleys, desert mesas, hills), start from real 1 m LiDAR / DEM elevation data plus a 3×–9× surrounding horizon vista skirt ([Outdoor & LiDAR terrain](references/terrain-and-lidar.md)) instead of hand-written math noise hills.

## 3. Real-scale sanity (a check, not the method)

Check eye height, body size, doorway/corridor clearance, step/jump/mantle reach, and camera clearance against the actual controller. Real-world footprints of the place you are evoking are useful for proportion. Fix anything that breaks the player body; never let a metric grid dictate the layout.

## 4. Terrain & collision in Kiwami

`kiwami-studio` supports full organic-world terrain and collision out of the box:
- **`createTerrain({ width, depth, segments, height })`** builds a heightfield mesh from a real `Float32Array` DEM (1 m LiDAR or sculpted heightmap) or sampler.
- **`game.level.addCollidable(objects, surface?)`** automatically registers an exact Jolt `HeightFieldShape` for `createTerrain` meshes and a world-space `MeshShape` trimesh for authored rock, ruins, and architecture.
- For custom setups, `kiwami-studio/physics` also exposes `world.addHeightField`, `world.addMesh`, `world.addBox`, `world.addConvexHull`, and direct `world.jolt` pass-through. Never flatten an organic world to boxes.

## 5. Proof: look and play

Run the [playtest](../playtest/SKILL.md) loop. Snap every key view in clay, put each beside its `refs/` frame, name the weakest thing per frame (shot · region · form problem · reference · fix), and fix it. Walk the whole route yourself at game speed, from eye height, at every camera mode; snagging, getting lost, or skipping the interesting part is a structural defect. Caption each eye-height still with one sentence on what the architecture offers the player there. As a check, look at plan and section with every label removed: is it still worth exploring? Never use bots or NavMesh runs as proof.

## 6. On-demand references (one hop)

| Trigger | Read |
|---|---|
| Spaces connect on paper but fail at eye height; landmarks, leading lines, affordance readability | [Spatial communication](references/spatial-communication.md) |
| Scale rings, real morphology, overhead sanity check | [Macro scale](references/macro-scale-and-blueprints.md) |
| Any outdoor world, 1 m LiDAR / DEMs, vista skirts, cliffs, paths, plinths stepping into slope | [Outdoor & LiDAR terrain](references/terrain-and-lidar.md) |
| Interiors, multi-floor buildings, stairwells, cover | [Interiors](references/interior-and-modular-blockout.md) |
