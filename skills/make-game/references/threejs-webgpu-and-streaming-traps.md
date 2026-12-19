# Three.js WebGPU visibility, streaming, and r187 stack

## Trigger
Draw calls drop yet frame time rises, cold load stalls on distant scenery, glTF compression breaks rigs, or you need a debug HUD, profiler, or third-party Three.js package on `WebGPURenderer` (r187+).

## Trap
Low draw-call counts hide CPU sorting, disabled frustum culling, and excessive MSAA attachment bandwidth. Aggressive offline mesh optimization can strip named joints or break bind poses. Installing a second GPU timestamp resolver inside `createGame()`, importing WebGL-only `ShaderMaterial`/`onBeforeCompile` packages on `WebGPURenderer`, or mixing Fiber 9 into a vanilla core with `@pmndrs/sky` causes invalid timings, silent shader failures, or `ERESOLVE` peer conflicts.

## Proven Mechanism
### Visibility, streaming & compression
- Partition static geometry by visibility cell before bundling: pass boot scenery via `createGame({ staticObjects })` and stream later cells via `game.level.addStatic(props)`. On WebGPU, verify first-frame object IDs during rapid turns against `meshletPipeline: false`.
- On r187+, evaluate [MeshletDrawingPipeline](https://threejs.org/docs/pages/MeshletDrawingPipeline.html) for opaque front-sided static meshes (two-phase Hi-Z). Budget skinned, transparent, and double-sided draws separately and prewarm pipelines before play.
- Watch `BatchedMesh` per-object culling/sorting CPU overhead; remember `BundleGroup` skips descendant frustum tests—never bundle distant cells together. For custom Hi-Z pyramids, use a flat storage buffer with conservative farthest depth (`max` standard Z, `min` reversed Z) and non-overlapping views.
- Preserve native DPR and 4× MSAA. On TBDR GPUs, discard multisample color storage only after resolve and only when no later pass loads it; retain resolved targets and downstream-sampled depth.
- Compile the start cell, coarse neighbor proxies, and stream manifest offline; keep distant high-detail assets out of the boot graph and keep proxies visible until decoded replacements upload.
- Compress rigged GLBs conservatively first: `gltf-transform optimize input.glb output.glb --flatten false --join false --simplify false --prune false`. Diff named nodes, bind poses, clips, and world transforms after decode; await `MeshoptDecoder.ready` before parsing.
- Read quantized vertex colors via normalized getters without double-normalizing. Verify production WASM under strict CSP with `'wasm-unsafe-eval'` in `script-src`.

### Standard debug HUD, profiling & verified r187 stack
- **Debug HUD & tuning:** Use **`Tweakpane v4`** via `blocks/debug-hud` for vanilla Three.js games (collapsed by default behind Backquote `~` / corner toggle; zero core SDK dependency bloat). For React shells around a canvas, use **`DialKit`** (or **`Leva`** for callback-heavy schemas) without adding React Three Fiber.
- **Single-timing-owner profiling rule:** Keep `createGame()` as the sole timestamp owner—display `game.gpuMs` (labeled as last GPU span; keep `null` as `unavailable`, never fake `0 ms`) and `renderer.info` (`render.drawCalls`, `render.triangles`, `render.frameCalls`, `compute.frameCalls`) inside `blocks/debug-hud`. Use **`WebGPU Inspector`** for pass/buffer/WGSL frame captures (re-measure uninstrumented on TBDR). Use standalone **`stats-gl`** only outside `createGame()` loops, gated on `renderer.hasFeature('timestamp-query')` with explicit async `renderer.resolveTimestampsAsync('render')` (and `'compute'` when used) after submission.
- **Authoring & gameplay stack (install per game, not in core SDK):** **`Theatre.js`** (author curves in Studio, ship `@theatre/core` + exported JSON synced to game clock), **`camera-controls`** (inspection/framing), **`recast-navigation`** (Wasm navmesh + Detour crowds), **`three-mesh-bvh`** (exact geometry raycast/proximity; `/webgpu` for compute), **`zustand/vanilla`** (shared low-frequency tuning state), **`Koota`** (ECS for large dynamic entity sets), **`three.quarks/webgpu`** (TSL batched particles), and **`@pmndrs/glyph/three`** (MSDF/Slug TSL world text).
- **WebGPU / r187 traps to skip:** Never import WebGL-only `ShaderMaterial` or `onBeforeCompile` packages onto `WebGPURenderer` (`pmndrs/postprocessing`, `troika-three-text` default path, `three-custom-shader-material`, root `three.quarks` GLSL batches, `r3f-perf` / `three-perf` / `three-inspect`)—use `RenderPipeline` + TSL or a verified `/webgpu` / `/nodes` export. Do not install Fiber 9 alongside `@pmndrs/sky` in vanilla core (`@pmndrs/sky` declares an optional Fiber `>=10` peer that triggers npm `ERESOLVE`).

## Check
Cold-cache transfer through the first playable frame meets the target set in `BRIEF.md`. Play a fast 180° turn and full backtrack under throttled bandwidth with zero missing cells, shader-compile hitches, WebGPU validation errors, or conflicting GPU timestamp resolvers.

## Evidence
Audit pinned runtime sources (`three/examples/jsm/pipelines/MeshletDrawingPipeline.js`, `three/src/renderers/common/Info.js`, `three/src/objects/BatchedMesh.js`, `engine/web/blocks/debug-hud/index.ts`) alongside a cold-cache waterfall trace and uncontended WebGPU timestamp capture.
