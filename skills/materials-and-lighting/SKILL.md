---
name: materials-and-lighting
description: Author and verify game-ready surfaces under calibrated neutral light at Gate 3, then stage lighting, atmosphere, hybrid GI, and native-DPR WebGPU performance budgets at Gate 4. Use for PBR and stylized/NPR look-dev, zero-Blender baking, six-view projection, anti-tiling, sun/sky/CCT lighting, and GPU timestamp profiling.
---

# Materials and lighting (Gates 3 & 4)

Separate **surface truth (Gate 3)** from **mood and staging (Gate 4)**. Verify every material under neutral white light with locked geometry, camera, and exposure before introducing colored lights, fog, bloom, or indirect bounce. Works identically for physically based and stylized/cel/painterly art directions: never let mood lighting mask broken surface values, seams, or shader noise.

## 1. Strict Gate 3 vs Gate 4 separation

- **Gate 3 — Neutral-light surface truth:** Freeze the Gate 2 mesh hash, transforms, UVs, and camera. Illuminate with calibrated neutral white light only (no colored key/fill, fog, bloom, or exposure overrides). Verify value/albedo ranges, roughness or specular/band response, seam continuity, anti-tiling, and fidelity to the approved art direction. Return any silhouette or topology defect to Gate 2.
- **Gate 4 — Mood lighting, atmosphere & perf:** Only after Gate 3 sign-off, stage sun/sky/CCT, practical fills, hybrid AO/GI, atmospheric depth, and tone mapping (`THREE.AgXToneMapping`). Hold native DPR with `≤ 8.33 ms` GPU p95 at `2560×1440` and mobile DPR 3 (`1170×2532` / `2532×1170`), `≤ 16.6 ms` at `3840×2160`, and `0` post-boot shader-compile hitches.

## 2. Agent-native tool & runtime ladder (use before headless Blender)

Check [Atlas](https://kiwami-studio.pages.dev/atlas) and prefer zero-GUI CLI/runtime tools before dropping into headless `bpy`:

1. **Intent → technique lookup:** Query [TexelAtlas](https://texelatlas.wrong.systems/) to map visual targets (PBR relief, cel banding, shadow hue-shifting, fog, GI) to verified algorithms and primary papers before writing shaders.
2. **Zero-Blender CPU PBR baking:** Use [BlueDraft Baker](https://github.com/ffmad/bluedraft-baker) (`bluedraft-baker bake --in raw.glb --config recipe.json --out out.glb --qa-dir maps`) to pack UVs, bake AO, apply finishes, and project decals directly into self-contained GLBs + linear ORM PNGs on CPU.
3. **Seamless PBR synthesis & atlas:** Use [hypbr](https://hypbr.vercel.app/) (`hypbr atlas search` / `hypbr synth <id> --size 2048`) for reference-calibrated, zero-seam (`0.00 px`) 15-map PBR sets with real-world tile sizes and glTF ORM packing.
4. **Geometry-locked multi-view projection:** Use [Potemkin 3D](https://github.com/wrong-nebula/potemkin3D#readme) (`node automation/cli.mjs doctor --json`, `job-start`) to project painted views back onto UV-mapped meshes with relief and validation.
5. **Real-time AO & multi-bounce GI:** Use [Fast-SDF-AO](https://wrong-nebula.github.io/Fast-SDF-AO/webgpu.html) for distance-field ambient occlusion + bent-normal colored bounce, and [RADIANT](https://wrong-nebula.github.io/radiant/) (`RadiantComputeEngine`, `applyRadiantGI`) for zero-bake 1/2/3-bounce WebGPU Compute GI (`0 ms` when static).
6. **Kiwami runtime blocks:** Use `kiwami-studio/materials` (`createMaterial`, `bindTexture`, `sampleHexAntiTiledPBR`), `kiwami-studio/lighting` (`createLighting`, `sunDirection`, `assertSkyAlignment`), `kiwami-studio/renderer` (`createKiwamiRenderer`, `assertAllNodeMaterials`, `setDebugMode`, `prewarm`), and `blocks/debug-hud` (`Tweakpane v4` tuning + single-timing-owner `game.gpuMs` / `renderer.info` telemetry; see [WebGPU stack & profiling traps](../make-game/references/threejs-webgpu-and-streaming-traps.md)).

## 3. Style-agnostic core invariants

- **Intentional shading normals:** Match normal authoring to the chosen style — real multi-scale tangent relief for physically grounded PBR, or clean geometric/custom face normals for cel, flat, and painterly looks. Never force stylized surfaces through a PBR micro-normal noise gate.
- **Quality ≠ bloom, neon emissives, or wet floors:** Never crutch on heavy bloom, neon emissive accents, or mirror-wet floors to fake realism or mood. Earn visual craft through silhouette, value grouping, authentic roughness contrast (dry matte vs. subtle worn sheen), surface breakup, and grounded bounce/shadow lighting — use bloom, emissives, or puddles strictly when the art direction explicitly demands them.
- **Physical brief before shader math & no placeholder VFX:** Describe lighting and surfaces like a cinematographer/architect first (light provenance, bounce, dry vs. worn patina) before choosing shader mechanisms; fix camera height/FOV before tweaking shaders. For impacts, smoke, fire, and explosions, use authored/video-extracted flipbooks with light-coupled brightness — never `Dodecahedron`/`Sphere` debris or blurry 2D Perlin-noise blobs.
- **Portrait phone check:** Inspect a narrow portrait phone frame alongside desktop beauty stills at both Gate 3 and Gate 4 to catch cropped framing, silhouette collapse, and mobile contrast issues early.
- **Color-space discipline:** Bind color/albedo maps as `THREE.SRGBColorSpace` and normal/ORM/data maps as `THREE.NoColorSpace` (`bindTexture(tex, 'color' | 'data')`). Require `isNodeMaterial === true` across all scene meshes (`assertAllNodeMaterials`).
- **Anti-tiling by surface class:** Apply stochastic hex-tile + variance-preserving blending (`sampleHexAntiTiledPBR`) on organic surfaces so macro tiling never betrays scale; preserve aligned repetition on structured architectural materials.
- **Diagnostic AOV inspection:** Verify surfaces and lighting through `createKiwamiRenderer` debug modes (`0` beauty, `2` world normals, `10` linear depth, `14` neutral metric clay, `27` AO visibility) rather than judging beauty frames alone.

## 4. On-demand references (1 hop deep)

Load only the reference matching the active art style and gate:

| Trigger | Read |
|---|---|
| Physically based surfaces, zero-Blender baking (`bluedraft-baker`), ORM packing, anti-tiling, or PBR normal-tilt gates | [PBR authoring and baking](references/pbr-authoring-and-baking.md) |
| Multi-view paint projection (`potemkin3D`), albedo de-lighting, or multi-wavelength tangent-normal extraction | [Six-view projection](references/six-view-projection.md) |
| Cel, toon, flat, painterly, or graphic art direction; terminator bands, shadow hue-shifting, or outline stability | [Stylized and NPR look-dev](references/stylized-and-npr-lookdev.md) |
| Gate 4 sun/sky/CCT, exposure, practical fills, real-time AO/GI (`Fast-SDF-AO`, `radiant`), fog, or WebGPU GPU timing | [Lighting, atmosphere, and GI](references/lighting-atmosphere-and-gi.md) |

## 5. Gate 3 & Gate 4 exit proof

1. **Gate 3 surface proof (neutral white light):** Present matched close-ups, light-sweep frames across grazing angles and seams, AOV normal/AO plates, and style-specific receipts (UV utilization + ORM/normal-tilt stats for PBR, or terminator/line-stability sweeps for stylized). **Stop for surface approval before lighting.**
2. **Gate 4 staging & perf proof:** Present lit beauty frames, indirect-only/AO AOVs (`debugMode = 27`), dynamic occlusion checks, `postBootCompiles === 0`, and uncontended native-DPR WebGPU `resolveTimestampsAsync('render')` p95 timing receipts meeting the target frame budget.
