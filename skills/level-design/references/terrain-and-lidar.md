# Terrain and LiDAR siting

## Trigger
An outdoor level sits on synthetic smooth hills, roads carve cliffs or ride tall berms, or settlements only fit after excavating a flat pit.

## Trap
Plan-view proximity hides vertical cliffs. Bulldozing a district flat destroys the natural landforms that framed the approach, sheltered flanks, and separated landmark silhouettes.

## Proven Mechanism
1. **Untouched 1 m LiDAR foundation:** Start with projected 1 m LiDAR ground elevations plus a surrounding Ring 3 horizon vista skirt for elevated overlooks. Verify vertical datum, units, and voids. Keep the pristine DEM immutable for cut/fill diffs; condition spurious pits and trace D8 steepest-drop drainage (`log_flow`) on a working copy to locate real washes, ridges, and benches.
2. **Landform-first siting:** Pair pacing bubbles with real topography—narrows for compression, benches or spurs for settlements, basins for reveals, and promontories for overlooks. Rank links with **anisotropic A*** using separate uphill, downhill, and cross-slope costs measured from controller trials. Forbid cliff crossings along every edge and use a lower-bound heuristic so a gorge never prunes a viable detour.
3. **Road profile optimization:** Fit road and trail heights globally across equal stations using Huber-reweighted terrain residuals plus a curvature penalty, subject to grade and frozen Gate 1A portal constraints. Inspect both shoulders for hillside rim embankments, reroute infeasible spans, and apply reversible spline cut-and-fill to a separate layer.
4. **Emilien et al. (2012) siting, conquest & per-footprint plinths:** Site buildings sequentially using **Emilien et al. (2012)** normalized interest maps `I_B(p) ∈ [0, 1]` (`Σ w = 1`), exact Euclidean circular-disk domination `Dom(p) = Σ (h(p) − h(q)) / (1 + ‖p − q‖²)` (`Dom ≥ +0.5 m` for overlooks/watchtowers), and bounded spacing sociability with zero overlapping footprints. Grow organic compound parcels via **Riemannian Anisotropic Conquest** (retaining all `MultiPolygon` components so no building strands outside walls). Grade terrain per footprint: step foundations into the slope on deep vertical plinths penetrating the raw DEM, feather aprons to walkable repose grades (`≤ 24°–30°`), and **recompute `slope_1m` directly from `dem_final`**.

## Hard Proof Gate
- Probe `z_terr − z_road` vertically every `0.5 m` along road center and both edges on the compiled mesh: reject any positive terrain poke, unintended air gap, or inverted road normal (`100%` upward: `+Z` in Blender/GIS, `+Y` in Three.js/glTF).
- Raycast all four corners of every building plinth and outdoor prop into the compiled terrain (`0` floating corners), verify `0.000°` discrepancy between saved `slope_1m` and `grad(dem_final)`, and walk the baked NavMesh across roads, aprons, and compound entries in both directions.

## Evidence
A fixed-spine terrain sweep produced `0` feasible routes across `100` seeds until connectivity reopened at Gate 1A with anisotropic travel costs, Emilien et al. (2012) siting, and per-building foundation plinths.
