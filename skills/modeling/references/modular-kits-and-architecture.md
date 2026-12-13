# Modular kits and architecture

## Trigger
An environment kit cracks at seams, flickers with Z-fighting, bloats draw calls and GLB transfer size, or snags players on decorative trim and uneven doorways.

## Trap
Modeling unique one-off rooms instead of a reusable kit multiplies authoring cost and cold-load bytes. Placing coplanar wall/slab faces flush causes depth-buffer Z-fighting, while centering pivots at arbitrary bounding-box midpoints breaks grid snapping and rotation alignment.

## Proven Mechanism
1. **Metric grid & pivot contract:** Lock every modular piece (wall, corner, opening, column, floor, roof, trim, cap) to a consistent world-space datum (`1 m`, `0.5 m`, or `0.25 m` increments, `1 unit = 1 m`). Place each piece's origin on a bottom-corner or centerline grid vertex with applied scale (`1, 1, 1`) and uniform facing axis so `90°` rotations snap cleanly without manual nudges.
2. **Real joints & zero Z-fighting:**
   - Separate masonry, panels, or architectural courses with real physical recesses or chamfered mortar/panel joints rather than overlapping coplanar faces (`> 5 mm` clearance or explicit recessed backing).
   - Cap interior walls cleanly below overhead floor slabs (`floor_h - slab_t - 0.01 m`) and close every exposed end-cap so sightlines and shadows never leak through hollow backsides.
   - Use trim strips and kit reuse across shared proportions; add per-instance variation through transforms, mirrored variants, or UV offsets instead of duplicating unique geometry.
3. **Simplified collision proxies:** Pair visually detailed kit meshes (beveled frames, fluted columns, chipped stone) with clean convex/box collision hulls matching the frozen Gate 1 metric envelope so movement and camera booms glide without snagging.
4. **Offline GLB optimization (`@gltf-transform/cli`):** Inspect and compress every kit before integration:
   ```sh
   gltf-transform validate kit.glb
   gltf-transform dedup kit.glb step1.glb
   gltf-transform prune step1.glb step2.glb
   gltf-transform weld step2.glb step3.glb
   gltf-transform meshopt step3.glb kit.opt.glb --level medium
   ```
   Use `gltf-transform optimize in.glb out.glb --texture-compress webp` for full passes, `simplify --ratio <r> --error <e> --lock-border true` to generate lower LODs without tearing kit seams, and `draco --method edgebreaker` only on static non-animated meshes. Preserve named instanced/articulated nodes (`--join-named false`) when runtime code addresses them.

## Hard Proof Gate
- `gltf-transform validate` passes with `0` errors; `gltf-transform inspect` confirms expected node names, draw/primitive counts, real-world meter bounds, and compressed bytes within the `≤ 2.5 MB` cold-load slice budget.
- Tiled assembly test in neutral clay shows `0` light leaks, `0` seam cracks, and `0` coplanar overlaps (`≤ 5 mm`) across straight runs, inside/outside corners, and stacked floors.
- Gate 1 bot traversal against the kit's collision proxies completes with `0` snags and identical clearance margins.

## Evidence
Enforcing corner-grid pivots, recessed physical joints, slab-clearance wall caps, and `gltf-transform` `dedup`/`prune`/`weld`/`meshopt` pipelines eliminates Z-fighting and seam cracks while keeping large modular environments within single-digit draw counts and tight cold-cache byte budgets.
