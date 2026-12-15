# Kiwami SDK Capabilities (`kiwami-studio@0.13.0`)

Headless runtime primitives live in `kiwami-studio/*` (Base UI layer) using plain TypeScript numbers. Controlled, source-owned heads are installed as editable code via `npx kiwami-studio add <block>` (shadcn layer).

| Subsystem | Import | Key primitives |
|---|---|---|
| Game runtime & loading | `kiwami-studio/game`, `kiwami-studio/loader` | `createGame` (default VisBuffer + TAA + VSM + Froxel Volumetrics + Hi-Z SSR, `postProcess`), `createLoader`, `withConcurrency`, `TechnicalLoader`, `loadCompressedGltf` |
| Lighting & atmosphere | `kiwami-studio/lighting` | `createLighting` (default VSM), `createSunRig`, `createSkyRig`, `VsmShadowNode`, `FroxelVolumetrics`, `SunShadowNode`, `createProbeVolume`, `configureOptics`, `createDaylightCycle`, `sampleDaylight` |
| Materials & PBR | `kiwami-studio/materials` | `createMaterial` (`sampleWorld`, `modifiers`, `onCompose`), `sampleTriplanarHex`, `applyWeathering`, `createUnlitMaterial`, `sampleHexAntiTiledPBR`, `createReflectingPool` |
| Foliage & trees | `kiwami-studio/foliage` | `createForest` (`onMaterial`, `sunAccess`), `createTree`, `scatterTrees`, `createPlantingBeds`, `createFoliage` |
| Physics (Jolt) | `kiwami-studio/physics` | `createPhysicsWorld`, `createCharacterBody`, `physicsBindings` (`getJoltBindings`), `mantle`, `ground` |
| Character & FPS arms | `kiwami-studio/character` | `createCharacter`, `createAlsPlayer` (`overlays`, `loadAsset`, `onModelReady`, `capsule`, `body`, `equipment`, `foley`), `createEquipment`, `createPlayer`, `bindAlsControls`, `createWeaponChoreographyPlayer` |
| Spatial audio | `kiwami-studio/audio` | `createAudioEngine`, `createGameAudio`, `extractAcousticTriangles`, `RaycastAcoustics`, `PhysicsFoleyRouter` |
| Enhanced input | `kiwami-studio/input` | `createEnhancedInput`, `attachKeyboardMouseAdapter`, `createGamepadAdapter`, `createTouchInputSurface` |
| HUD shell & screen stack | `kiwami-studio/ui`, `kiwami-studio/ui-theme` | `createHudShell`, `acquireScreenStack`, `WorldPromptLayer`, `createHoldRing`, `createSegmentedMeter`, `applyBlockTheme` |
| Controlled head blocks | `npx kiwami-studio add ...` | `environment`, `character`, `materials`, `foliage`, `hud`, `hud-shooter`, `hud-racer`, `menu-title`, `menu-pause`, `debug-hud`, `loader` |
