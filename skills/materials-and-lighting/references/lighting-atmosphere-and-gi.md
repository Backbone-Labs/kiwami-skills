# Lighting, atmosphere, and GI

## Trigger
Entering Gate 4 with approved Gate 3 surfaces to establish mood, time-of-day, indirect bounce, atmospheric depth, and verified native-DPR WebGPU frame budgets.

## Trap
Compensating for dark shadows with high flat ambient light washes out form and kills contact grounding. Misaligned sky discs and shadow-casting suns create impossible shadows. Uncapped shadow-casting practicals, unprewarmed shaders, or unverified wall-clock timings hide GPU spikes and blow mobile/4K budgets.

## Proven Mechanism
1. **Calibrated sun, sky & exposure (`kiwami-studio/lighting`):** Use `createLighting(renderer, scene)` (`@pmndrs/sky` physical LUTs + directional sun + moon + pooled practicals). Align shadow direction with the sky disc via `sunDirection(azimuth, elevation)` and enforce `assertSkyAlignment(...)`. Drive exposure from physical presets (`exposure('noon' | 'golden' | 'dusk')` or `setTimeOfDay(hour)`) under `THREE.AgXToneMapping` (`renderer.outputColorSpace = THREE.SRGBColorSpace`).
2. **Pooled practical fills & shadow discipline:** Keep shadow-casting practicals strictly bounded (`addShadowSpot` pool ceiling `≤ 2`, non-shadow `addFill` pool `≤ 11`), fade practicals smoothly by sun elevation, and disable `shadow.autoUpdate` when inactive. Fit sun shadow frustums tightly to active bounds (`fitShadowToObject`).
3. **Real-time AO & hybrid multi-bounce GI:**
   - Default renderer (`createKiwamiRenderer`): uses `three/tsl` `SSGINode` (`tier: 'high'`) or `GTAONode` (`tier: '120hz'`) with edge-aware bilateral denoise and upsampling; inspect visibility via `setDebugMode(27)`.
   - Distance-field AO & colored bounce: use [Fast-SDF-AO](https://wrong-nebula.github.io/Fast-SDF-AO/webgpu.html) (SDF + contact BVH or Hi-Z contact `setContactMode(1)`, `12 B/px` tangent-plane history, bent-normal multi-bounce `setPBR(true)`, or WebGPU world-space hash AO cache at `0.619 ms/f` settled on Apple M1).
   - Dynamic multi-bounce GI: use [RADIANT](https://wrong-nebula.github.io/radiant/) (`RadiantComputeEngine.createFromRenderer`, `sampleMeshPatches`, `applyRadiantGI`, `engine.inferTokens(worldTokens)` — `0 ms` when static; set `engine.frameBudgetMs = 1` to time-slice dynamic updates at ~`0.6 ms` median/slice).
4. **Zero-hitch prewarm & native-DPR profiling (`kiwami-studio/renderer`):** Call `await ctx.prewarm(scene, camera)` during boot so `telemetry.postBootCompiles === 0`. Time an uncontended production build at native DPR using WebGPU `timestamp-query` (`renderer.resolveTimestampsAsync('render')` / `'compute'`, built into `createKiwamiRenderer` when `trackTimestamp: true`).

## Hard Proof Gate
- **Alignment & occlusion proof:** `assertSkyAlignment` passes; moving an occluder visibly updates indirect bounce/contact shadows across beauty (`debugMode = 0`) and AO visibility (`debugMode = 27`) plates; lit-to-shade luminance ratio matches art-directed contrast without flat ambient wash.
- **Zero compile hitches:** `telemetry.postBootCompiles === 0` across a full gameplay traversal and camera sweep.
- **Uncontended native-DPR GPU budget:** WebGPU timestamp p95 `≤ 8.33 ms` at `2560×1440` and mobile DPR 3 (`1170×2532` / `2532×1170`), `≤ 16.6 ms` at `3840×2160`, with zero console, CSP, or WebGPU validation errors.

## Evidence
`engine/web/blocks/lighting/index.ts` enforces sky-to-shadow alignment (`dot > 0.9999`) and bounded practical pools; `engine/web/blocks/renderer/index.ts` measures exact GPU intervals via `resolveTimestampsAsync('render')` and exposes `debugMode` AOVs (`0/2/10/14/27`); `Fast-SDF-AO` and `RADIANT` demonstrate sub-millisecond settled/sliced WebGPU AO and 1–3-bounce GI on Apple Silicon Metal 3.
