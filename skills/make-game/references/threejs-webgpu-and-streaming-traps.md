# Three.js WebGPU visibility and cold streaming

## Trigger
Draw calls drop yet frame time rises, the first playable frame stalls waiting on distant scenery, or glTF compression corrupts rigs only in production builds.

## Trap
Low draw-call counts hide CPU sorting, disabled frustum culling, and excessive MSAA attachment bandwidth. Aggressive offline mesh optimization can strip named joints, break bind poses, or push decode cost onto first interaction.

## Proven Mechanism
- Partition static world geometry by visibility cell before bundling. In Kiwami, pass boot scenery via `createGame({ staticObjects })` and stream later cells via `game.level.addStatic(props)`. On WebGPU, verify first-frame object IDs during rapid camera turns against `meshletPipeline: false`.
- Inspect the pinned Three.js revision first. On r187+, evaluate [MeshletDrawingPipeline](https://threejs.org/docs/pages/MeshletDrawingPipeline.html) for eligible opaque front-sided static meshes (two-phase Hi-Z seeds current depth from previous visibility and retests clusters). Budget skinned, transparent, and double-sided draws separately and prewarm pipelines before play.
- Watch `BatchedMesh` per-object culling and default sorting CPU overhead, which can fragment draw runs. Remember the standard pipeline skips descendant frustum tests inside a `BundleGroup`—never bundle distant cells together.
- For custom Hi-Z pyramids, use a flat storage buffer with per-level offsets and extents, successive dispatches, and conservative farthest depth (`max` for standard Z, `min` for reversed Z). Handle odd dimensions and avoid overlapping read/write texture views.
- Preserve native DPR and 4× MSAA. On tile-based GPUs (TBDR), discard multisample color storage only after resolve and only when no subsequent pass loads it; retain resolved targets and any depth buffer sampled downstream. Re-validate across resize and render-pass boundaries.
- Compile the start cell, coarse neighbor proxies, and stream manifest offline; keep distant high-detail assets out of the initial module graph. Preload cells by time-to-crossing and keep resident proxies visible until replacements finish decoding and GPU upload.
- Compress rigged GLBs conservatively first: `gltf-transform optimize input.glb output.glb --flatten false --join false --simplify false --prune false`. Diff named nodes, bind poses, clips, and sampled world transforms after decode. Await `MeshoptDecoder.ready` and register it before parsing.
- Read quantized vertex colors through normalized attribute getters, preserving alpha and expanding to float before edits; never divide normalized values twice. Verify production WASM under strict CSP with `'wasm-unsafe-eval'` in `script-src`.

## Hard Proof Gate
Cold-cache network transfer through the first playable frame (scripts, WASM decoders, and critical boot assets) must total **≤ 2.5 MB**. Replay a fast 180° turn and full backtrack under throttled bandwidth with zero missing cells, state loss, shader-compile hitches, or WebGPU validation errors.

## Evidence
Audit the pinned runtime sources directly (`three/examples/jsm/pipelines/MeshletDrawingPipeline.js`, `three/src/renderers/common/StandardDrawingPipeline.js`, and `three/src/objects/BatchedMesh.js`) alongside a clean cold-cache waterfall trace and GPU timestamp capture.
