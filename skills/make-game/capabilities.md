# Kiwami capability index

One row per SDK subsystem mapped to `engine/web/package.json` exports. Open the pointer before using a row. Machine-readable copy: `capabilities.json`.

| State | Meaning |
|---|---|
| `WIRED` | Reachable through a package export in `engine/web`. |
| `PARTIAL` | Some primitives are reachable; **Missing** lists the rest. |

| Subsystem | State | Import | Core primitives | Missing | Pointer |
|---|---|---|---|---|---|
| Runtime & host | WIRED | `kiwami` | `createWebHost`, `HostServices`, `showBootError` | — | `dist/index.d.ts` |
| Game runtime | WIRED | `kiwami/game` | `createGame`, `Game`, `GameOptions`, `GameView`, `GameLevel` | — | `dist/game/index.d.ts` |
| Loading | WIRED | `kiwami/game` | `TechnicalLoader`, `loadCompressedGltf` | — | `dist/game/index.d.ts` |
| Frame budget degradation | WIRED | `kiwami` | `FrameEvents` | — | `dist/units.d.ts` |
| Transform & entities | WIRED | `kiwami` | `Transform`, `EntityHandle`, `worldPos`, `rotation`, `EntityEntry` | — | `dist/index.d.ts` |
| Parent & socket hierarchy | PARTIAL | `kiwami` | `SocketHandle`, `SocketEntry` | generic AttachTo (ext 45, #214) | `dist/index.d.ts` |
| Camera | PARTIAL | `kiwami` | `camera`, `CameraPlacement`, `CameraLens`, `LevelCamera`, `createTopDownRig` | camera.attach (ext 45, #214) | `dist/camera/placement.d.ts` |
| Physics: bodies, raycast, sweep & overlap (Jolt) | PARTIAL | `kiwami` | `BodySpec`, `Collider`, `CollisionEvent`, `collisionLayers`, `WorldQuery` | kinematic character (world.character over CharacterVirtual, #89) | `dist/index.d.ts` |
| Physics facade & query recipes | WIRED | `kiwami/physics` | `LevelPhysics`, `BodyWriter`, `ColliderWriter`, `mantle`, `ground` | — | `dist/physics/index.d.ts` |
| Standalone physics | WIRED | `kiwami/physics` | `createPhysicsWorld`, `PhysicsBox`, `RigidBodyConfig`, `RigidBody`, `PhysicsImpact`, `createCharacterBody`, `CharacterBody` | — | `dist/physics/index.d.ts` |
| 2D physics helpers | WIRED | `kiwami` | `circle2dBody`, `capsule2dBody`, `aabb2dCollider`, `attachAabb2d`, `spawn2d` | — | `dist/physics2d.d.ts` |
| Animation & AnimGraph | WIRED | `kiwami` | `createAnimController`, `AnimController`, `LevelAnim`, `AnimGraphHandle`, `AnimMontageOptions` | — | `dist/anim.d.ts` |
| GPU VFX | WIRED | `kiwami` | `VfxHandle`, `VfxEntry` | — | `dist/units.d.ts` |
| Meshes, materials & lights | WIRED | `kiwami` | `MeshHandle`, `MaterialHandle`, `LightEntry`, `LIGHT_LIMITS`, `linearRgb` | — | `dist/index.d.ts` |
| Atmosphere & sky | WIRED | `kiwami` | `Atmosphere`, `LevelAtmosphere`, `SkyMode`, `SunState`, `kelvin` | — | `dist/atmosphere/index.d.ts` |
| Sprites, pixel surface & DoF | WIRED | `kiwami` | `PixelSurfaceOp`, `pixelSurfaceId`, `TexelRect`, `PixelFit` | — | `dist/index.d.ts` |
| Save & storage | WIRED | `kiwami` | `saveSlot`, `SaveSnapshot`, `WebStorageAdapter`, `HostStorage` | — | `dist/index.d.ts` |
| Game UI | WIRED | `kiwami/ui` | `createUi`, `GameUi`, `HudRoot`, `UI_THEMES`, `projectWorldToScreen`, `resolveHudFrame`, `resolveHudSafeRect`, `createHudShell`, `createScreenStack`, `WorldPromptLayer`, `renderBindingGlyph`, `createHoldRing`, `createSegmentedMeter`, `formatHudCount`, `HUD_COLORS` | — | `dist/ui/index.d.ts` |
| Game UI block themes | WIRED | `kiwami/ui-theme` | `applyBlockTheme`, `loadVisualTasteTokens`, `themeFromVisualTaste` | — | `dist/ui/block-theme.d.mts` |
| Character controller & third-person camera | WIRED | `kiwami/character` | `createCharacter`, `createCharacterAnimation`, `createThirdPersonCamera`, `extendCharacterGltfLoader`, `probeFoot` | — | `dist/character/index.d.ts` |
| Character perspectives | WIRED | `kiwami/character` | `CharacterMode`, `CharacterView`, `rigBonesFromModel`, `CharacterAnimState`, `ViewmodelEquipment`, `createViewmodelPresentation`, `ViewmodelArms` | — | `dist/character/index.d.ts` |
| Enhanced input | WIRED | `kiwami/input` | `createEnhancedInput`, `mappingContext`, `delta2dAction`, `pointerMotionBinding`, `mountTouchOverlay`, `resolveBindingGlyph`, `BindingGlyph` | — | `dist/input/index.d.ts` |
| Audio | WIRED | `kiwami-studio/audio` | `createAudioEngine`, `spatial3d`, `RaycastAcoustics`, `MovingEmitterTracker`, `PhysicsFoleyRouter` | — | `src/audio/index.ts` |
| Presets | WIRED | `kiwami/preset` | `encodePreset`, `decodePreset`, `PRESET_MOODS`, `Preset` | — | `dist/preset/index.d.ts` |
