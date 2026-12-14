# Organic and foliage

## Trigger
Rocks read as blobby noise spheres, trees look like flat crossed billboards, foliage tanks WebGPU frame time from alpha-cutout overdraw, or distant LODs visibly pop in shape or color.

## Trap
Sculpting organic assets from ad-hoc displaced spheres loses geological strata and botanical branching rhythm. Stacking large transparent alpha-tested leaf quads overdraws the framebuffer and blows the `≤ 8.33 ms` GPU budget, while switching LODs by fixed distance instead of screen-space size causes distracting canopy pop-in.

## Proven Mechanism
1. **Geological rocks (`loverocks`):** Use [loverocks](https://github.com/wrong-nebula/loverocks) (Rust/WASM SDF joint-set fractures across 13 geological types) to generate strata, fracture openings, and attribute-aware 3-tier LOD packs (`LOD0`/`LOD1`/`LOD2` sharing source coordinates). Sweep triangle budgets quantitatively via its CLI:
   ```sh
   node automation/cli.js curve --budgets 300,600,1200 --method skeleton
   ```
   Reject silhouettes that collapse into featureless domes in neutral clay; keep fracture faces and overhangs readable at target viewing size.
2. **Species-accurate trees & impostors (`EX3D Tree Lab` / `ProcThreeTree`):**
   - Use [EX3D Tree Lab](https://github.com/EX3D/treelab) (104 species, screen-size LOD selection, mesh-verified multi-view impostors with `Tree | Impostor` blink and hand-over measurement) or [ProcThreeTree](https://github.com/SamG-Coder/ProcThreeTree) (908 plant presets, 3-level Game LODs, `Trunk + limbs` collision export, and shader wind data) instead of hand-coding cylinder-and-sphere trees.
   - Author trunks and primary branches with hierarchical taper and natural fork angles; keep collision proxies restricted to solid trunks, major limbs, and rock cores.
3. **Instanced opaque leaf clusters (`kiwami-studio/foliage`):** For near/mid foliage and undergrowth, use `kiwami-studio/foliage` (`createFoliage(clusters, seed)` and `curvedBlade(length, width, fold)`) to instance curved, folded, **opaque** geometric leaf blades with outward-blended canopy normals and TSL wind/back-lighting — avoiding alpha-cutout overdraw in both realistic and stylized games. Where alpha cards are unavoidable, trim tightly to the silhouette and draw opaque bark before cutouts.
4. **Screen-size LODs & impostor parity:** Drive LOD and impostor hand-over by **projected screen height**, not raw camera distance. Match linear illumination, per-card coverage, and wind phase between hero geometry and distant impostors; never use solid opaque crown shells to mask empty gaps.

## Hard Proof Gate
- Neutral-clay plates of hero rocks, trees, and foliage clusters confirm crisp silhouettes, `0` leaf/rock interpenetration with adjacent walls or props (BVH clearance check), and `0` floating ground debris (`≤ 3 mm` contact).
- Side-by-side `LOD0` / `LOD1` / `LOD2` / impostor comparisons at hand-over screen size verify silhouette continuity and linear color parity (no sudden density fill-in or brightness shift).
- Uncontended WebGPU GPU timing confirms foliage and distant impostors stay within the `≤ 8.33 ms` (`2560×1440`) frame budget with `0` console or GPU errors.

## Evidence
Instanced opaque curved geometry (`curvedBlade`) eliminates alpha-test overdraw on near foliage; in multi-thousand-tree WebGPU benchmarks, matching linear lighting and coverage reduced impostor channel bias from `15.77` to `2.13` (0–255) while confirming distant billboard overdraw as the primary GPU bottleneck to budget against.
