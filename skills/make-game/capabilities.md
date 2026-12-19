# Kiwami SDK Capabilities (`kiwami-studio@1.0.2`)

Headless runtime primitives live in `kiwami-studio/*` (Base UI layer) using plain TypeScript numbers. Controlled, source-owned heads are installed as editable code via `npx kiwami-studio add <block>` (shadcn layer).

| Subsystem | Import | Key primitives |
|---|---|---|
| Game runtime & loading | `kiwami-studio/game`, `kiwami-studio/loader` | `createGame` (default tear-free VisBuffer + TAA + VSM + Froxel Volumetrics + Hi-Z SSR + `virtualTextures`, `terrainSplat`, `foliage` & `bakedLighting` telemetry, lean MRT auto-skip, `postProcess` with `depthZ`), `createLoader`, `withConcurrency`, `TechnicalLoader`, `loadCompressedGltf` |
| Visual verification | `npx kiwami-studio snap`, `?view=` | `snap <url> [--phone] [--out]` (headless WebGPU PNG + console errors + `game.gpuMs`), `?view=beauty\|clay\|wireframe\|normals\|ao` or `game.render.setView(view)` |
| Lighting & atmosphere | `kiwami-studio/lighting`, `npx kiwami-studio bake` | `createLighting` (default VSM), `createSunRig`, `createSkyRig`, `VsmShadowNode`, `FroxelVolumetrics`, `SunShadowNode`, `createProbeVolume`, `loadBakedLighting`, `applyBakedLighting` (`.kwbake` directional bounce lightmaps via Metal / CPU BVH), `configureOptics`, `createDaylightCycle`, `sampleDaylight` |
| Materials & PBR | `kiwami-studio/materials` | `createMaterial` (`sampleWorld`, `modifiers`, `onCompose`, `virtualTexture`), `createVirtualTextureCache` (feedback-driven SVT + `r32uint` indirection + LRU eviction), `loadKtx2Texture` / `uploadTextureExplicitMips` (Safari-safe explicit-mip KTX2 upload + LOD clamping), `createUberMaterial`, `applyWorldMeshBlend`, `sampleTriplanarHex`, `applyWeathering`, `createUnlitMaterial`, `sampleHexAntiTiledPBR`, `createReflectingPool` |
| Foliage & trees | `kiwami-studio/foliage` | `createForest` (default-on WebGPU compute frustum/SSE/Hi-Z culling + `drawIndexedIndirect`, `onMaterial`, `sunAccess`), `createFoliageField`, `createTerrainSplatField` (unified 4-channel world-space GPU splat/wear field + analytic TSL relief normals + `serialize()`/`restore()`), `GpuFoliageCuller`, `createTree`, `scatterTrees`, `createPlantingBeds`, `createFoliage` |
| Physics (Jolt) | `kiwami-studio/physics` | `createPhysicsWorld`, `createCharacterBody`, `physicsBindings` (`getJoltBindings`), `mantle`, `ground` |
| Character & FPS arms | `kiwami-studio/character` | `createCharacter`, `createAlsPlayer` (`overlays`, `loadAsset`, `onModelReady`, `capsule`, `body`, `equipment`, `foley`), `createEquipment`, `createPlayer`, `bindAlsControls`, `createWeaponChoreographyPlayer` |
| Spatial audio | `kiwami-studio/audio` | `createAudioEngine` (pooled 3D `PannerNode`s + static one-shot fast path), `createGameAudio`, `AUDIO_WORKLET_URL`, `getAudioWorkletUrl`, `extractAcousticTriangles`, `RaycastAcoustics`, `PhysicsFoleyRouter` |
| Enhanced input | `kiwami-studio/input` | `createEnhancedInput`, `attachKeyboardMouseAdapter`, `createGamepadAdapter`, `createTouchInputSurface` |
| HUD shell & screen stack | `kiwami-studio/ui`, `kiwami-studio/ui-theme` | `createHudShell`, `acquireScreenStack`, `WorldPromptLayer`, `createHoldRing`, `createSegmentedMeter`, `applyBlockTheme` |
| Controlled head blocks | `npx kiwami-studio add ...` | `environment`, `character`, `materials`, `foliage`, `hud`, `hud-shooter`, `hud-racer`, `menu-title`, `menu-pause`, `debug-hud`, `loader` |
