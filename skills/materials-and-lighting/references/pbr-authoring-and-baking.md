# PBR authoring and baking

## Trigger
A physically based asset reads as plastic, flat, repetitively tiled, or loses micro-surface crispness under a moving neutral white light.

## Trap
Flat `#8080FF` normal maps pass visual glances when busy albedo hides them. Swapping sRGB/linear color spaces or ORM channels washes out roughness and crushes metalness. Hand-scripting headless Blender bake graphs wastes time when CPU bakers and periodic PBR synthesizers already produce verified glTF maps.

## Proven Mechanism
1. **Source before synthesis:** start from scanned or calibrated tileables (Poly Haven, Fab/Quixel, owned packs) that match the reference; use Blender's baker (`blender-texture-baking` skill where available) for high-to-low normals, AO and curvature on hero assets.
2. **Bounce lighting:** static scenes can bake directional bounce lightmaps with `npx kiwami-studio bake --input <scene.json|model.glb>`.
3. **Linear ORM packing & colour spaces:** AO in **R**, roughness in **G**, metalness in **B**. In `kiwami-studio/materials`, call `bindTexture(albedo, 'color')` (sRGB) and `bindTexture(normal | orm, 'data')` (linear), or build triplanar surfaces with `createMaterial({ textures, scale })` (aligned and unweathered by default; opt in with `rotate: true` for organic hex anti-tiling and `weathering: true` or explicit `wetness`/`puddles`/`patina` for aging).
4. **Anti-tiling by surface class:** organic surfaces (soil, stone, plaster, foliage) opt in to `rotate: true` or sample through `sampleHexAntiTiledPBR` (`kiwami-studio/materials`, source in `engine/web/src/materials/hexTiling.ts`, `allowRotation = false` by default) to break macro tiling without blurring normals. Keep structured surfaces (board-formed concrete, brick, planks, tiles, panels) grid-aligned with default `createMaterial()`.
5. **Plausible reflectance:** no crushed `0.0` blacks or blown whites in dielectric albedo; separate painted vs. bare metal in metalness/roughness; never bake cast shadows into albedo.
6. **Optimize delivery:** `gltf-transform optimize in.glb out.glb --texture-compress webp`.

## Diagnostics (PBR only; inform, never approve)
- UV utilization, overlaps and padding; probe a few ORM texels to confirm channel order.
- Tangent-normal relief: when the style is PBR, a flat `#8080FF` map on a surface meant to have relief is a defect. Measuring p95 tilt over the relief mask (a healthy value is around 8° or more) helps find it.
- Neutral light sweep with a grey albedo override: highlights should roll across relief instead of staying painted in place.

## Proof
Close-ups and gameplay-distance snaps under neutral light beside the matching `refs/` surfaces, and a light sweep clip on hero surfaces.
