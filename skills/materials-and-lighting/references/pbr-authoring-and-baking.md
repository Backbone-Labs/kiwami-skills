# PBR authoring and baking

## Trigger
A physically based asset reads as plastic, flat, repetitively tiled, or loses micro-surface crispness under a moving neutral white light.

## Trap
Flat `#8080FF` normal maps pass visual glances when busy albedo hides them. Swapping sRGB/linear color spaces or ORM channels washes out roughness and crushes metalness. Hand-scripting headless Blender bake graphs wastes time when CPU bakers and periodic PBR synthesizers already produce verified glTF maps.

## Proven Mechanism
1. **Zero-Blender CPU baking (`bluedraft-baker`):** For untextured hard-surface assemblies, bake UVs, CPU ambient occlusion, procedural finishes, and decals into a self-contained GLB plus lossless QA plates in four stages:
   - **Pre-pass:** Decompress Meshopt and run `dequantize()` (`@gltf-transform/core` + `MeshoptDecoder`) into one embedded uncompressed buffer before baking.
   - **Selective UV unwrap:** Pre-unwrap UV-less hollow, concave, or decal-receiving CAD parts (`xatlas` WASM or `sculta` LSCM `unwrap()`) so default box projection never overlaps interior walls onto exterior AO or decals.
   - **Offline bake:** Point `plate.dir` at local CC0 or self-authored PNG tile folders instead of embedded `builtin:*` plates. For articulated meshes, set `group_mode: "layers"` with `preserve_layer_transforms: true` (1-level moving pivots survive intact; nested multi-level hierarchies flatten to root siblings and re-parent post-bake or at runtime):
     ```sh
     bluedraft-baker doctor --json
     bluedraft-baker bake --in raw.glb --config recipe.json --out out.glb --out-png out-png.glb --qa-dir maps --res 2048 --ao-dirs 48
     ```
   - **Delivery post-pass:** Inspect `maps/{basecolor,normal,orm,emissive}.png`, then run `gltf-transform` `quantize` + `meshopt` on the uncompressed `FLOAT32` output to cut delivery GLB size by ~60–76%.
2. **Seamless tileable PBR (`hypbr`):** For tiling surfaces, query the 500-material calibrated atlas or synthesize exact periodic (`0.00 px` seam error) sets:
   ```sh
   hypbr atlas search "<surface>"
   hypbr synth <material_id> --size 2048 --weather-preset aged
   ```
   Use the spec card's `real_world_size_m` for physical UV scale and measured roughness/metalness bounds.
3. **Linear ORM packing & color spaces:** Pack cavity AO in **R**, calibrated roughness in **G**, and metalness in **B** (`orm.png`). In `kiwami-studio/materials`, call `bindTexture(albedo, 'color')` (`THREE.SRGBColorSpace`) and `bindTexture(normal | orm, 'data')` (`THREE.NoColorSpace`), or construct triplanar hex-anti-tiled surfaces via `createMaterial({ textures, scale, groundY })`.
4. **Anti-tiling by surface class:** On organic surfaces (soil, stone, foliage, plaster), sample through `sampleHexAntiTiledPBR(albedo, normal, orm, uv, meanAlbedo)` so stochastic hex rotations with `dFdx`/`dFdy` gradients and variance-preserving blending eliminate macro tiling without blurring normals. Keep structured surfaces (brick, tiles, panels) grid-aligned.
5. **Measured reflectance discipline:** Keep dielectric albedos within physically plausible linear bounds (avoid crushed `0.0` blacks or blown `> 0.85` whites), separate painted vs chipped bare-metal zones in metalness/roughness, and never bake cast shadows into albedo.

## Hard Proof Gate
- **UV & channel audit:** Unique chart interiors achieve `≥ 75%` atlas utilization excluding gutters, zero unintended overlaps, mip-safe padding, and verified probe texels confirming `R=AO, G=Roughness, B=Metalness` with linear data sampling.
- **Tangent-normal relief gate (PBR only):** Name the intended relief mask before tuning. Decode shipped mip-0 tangent normals from `[0, 1]` to `[-1, 1]`, normalize, and compute `degrees(acos(clamp(z, -1, 1)))` over occupied mask texels. Require **`p95_tilt_deg >= 8°`**; flat `#8080FF` auto-fails.
- **Neutral light-sweep proof:** Sweep a single white light across grazing angles and chart seams with fixed exposure and a uniform-gray albedo override; verify highlights roll across relief rather than staying painted in place.

## Evidence
`bluedraft-baker` bakes 4K/2K multi-part assemblies on CPU in `< 2 s` without Blender or Python while emitting inspectable `basecolor.png`, `normal.png`, and `orm.png` plates; `hypbr` calibrates 400 materials against 449 CC0 photometric scans with `0.00 px` wrap error; `sampleHexAntiTiledPBR` in `engine/web/blocks/materials/hexTiling.ts` preserves tangent-frame orientation via inverse per-cell normal rotation.
