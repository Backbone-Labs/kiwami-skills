# Kiwami SDK Capabilities (`kiwami-studio@0.5.0`)

Every runtime subsystem lives in `kiwami-studio/*` using plain TypeScript numbers. Visual/UI skins are installed as editable source via `npx kiwami-studio add <block>`.

| Subsystem | Import | Key primitives |
|---|---|---|
| Game runtime & loading | `kiwami-studio/game` | `createGame`, `TechnicalLoader`, `loadCompressedGltf` |
| Lighting & atmosphere | `kiwami-studio/lighting` | `createLighting`, `createDaylightCycle`, `sampleDaylight`, `createProbeGrid` |
| Materials & PBR | `kiwami-studio/materials` | `createMaterial`, `createUnlitMaterial`, `sampleHexAntiTiledPBR`, `createReflectingPool` |
| Foliage & trees | `kiwami-studio/foliage` | `createForest`, `createTree`, `scatterTrees`, `createPlantingBeds` |
| Physics (Jolt) | `kiwami-studio/physics` | `createPhysicsWorld`, `createCharacterBody`, `physicsBindings` (`getJoltBindings`), `mantle`, `ground` |
| Character & FPS arms | `kiwami-studio/character` | `createCharacter`, `createAlsPlayer`, `createPlayer`, `bindAlsControls`, `createRifleEquipment`, `createWeaponChoreographyPlayer` |
| Spatial audio | `kiwami-studio/audio` | `createAudioEngine`, `createGameAudio`, `RaycastAcoustics`, `PhysicsFoleyRouter` |
| Enhanced input | `kiwami-studio/input` | `createEnhancedInput`, `attachKeyboardMouseAdapter`, `createGamepadAdapter`, `createTouchInputSurface` |
| HUD shell & screen stack | `kiwami-studio/ui`, `kiwami-studio/ui-theme` | `createHudShell`, `acquireScreenStack`, `WorldPromptLayer`, `createHoldRing`, `createSegmentedMeter`, `applyBlockTheme` |
| Source-owned UI blocks | `npx kiwami-studio add ...` | `hud`, `hud-shooter`, `hud-racer`, `menu-title`, `menu-pause`, `debug-hud` |
