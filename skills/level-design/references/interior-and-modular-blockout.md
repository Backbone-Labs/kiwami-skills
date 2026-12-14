# Interior and modular blockout

## Trigger
An indoor, multi-floor, stealth, CQB, or dungeon bubble feels cramped, funnels players into dead ends, clips the camera in doorways, breaks vertical navigation, or drifts out of sync with the frozen Gate 1A exterior shell.

## Trap
Solid exterior shells with non-enterable facades kill systemic play, while shrinking real-world rooms into uniform shoeboxes breaks architectural hierarchy and camera clearance. Sizing spaces without stairwell headroom, flanking loops, or locked exterior portals turns corridors into one-way traps and breaks AI navigation.

## Proven Mechanism
1. **Anchor interiors to frozen Gate 1A portals & room hierarchy:** Respect every locked exterior aperture, floor elevation, and structural footprint from the macro shell. Differentiate real-world room scales—monumental public halls/atriums, standard tactical rooms, and tight service/flank passages—rather than stamping uniform small boxes.
2. **Zero-install brush blockout & assertions (`caulker-3d`):** Inspect the DSL with `npx -y -p caulker-3d caulker-3d spec`, author declarative `Caulker-Pipe` levels (`room`, `carve_door`, `cover`, `attach`, `mirror`) with inline proof assertions (`assert leaks == 0`, `assert flank_routes("a", "b") >= 2`, `assert cover_ratio("a", "b") >= 0.3`), and compile/verify with:
   ```sh
   npx -y -p caulker-3d caulker-3d eval --strict --glb level.glb --draw level.svg --render level.png level.caulk
   npx -y -p caulker-3d caulker-3d verify-map arena.map --reach spawn_a:spawn_b
   ```
   Use its built-in voxel navmesh, capsule clearance, A* reachability, zero-GPU 4-view PNG/SVG previews, and `.glb`/`.map`/`.tscn`/`.usda` export before hand-rolling brush tooling.
3. **Hollow multi-floor synthesis (Bruls 2000 + Marson & Musse 2010):** Reserve vertical circulation (`Stairwell_Core` with `≤ 35°` stairs and flat supported top/bottom landings) before subdividing floorplates. Run **Bruls et al. (2000)** squarified treemap subdivision (`100%` area conservation, `0` overlaps) plus **Marson & Musse (2010)** post-subdivision corridor carving on large floors. Connect every walkable room and landing in an adjacency graph, compute an MST, and add **cycle-closing loop doors/flanks** (breaches, balconies, vents, alternate stairs).
4. **Clean structural joints & metric-derived cover:** Derive headroom (`≥ 2.20 m` for humanoids), doorway shoulder/camera clearance, low cover (crouched eye protection + standing peek), and high cover directly from locked Step 2 player metrics. Snap modular kits to `1 m` / `0.5 m` datums, cap 1F interior walls at `floor_h - slab_t - 0.01 m` (zero slab Z-fighting), stop stairwell guardrails strictly at the top step, and keep cover clear of doorway openings.
5. **Turner (2001) 3D VGA & Game AI Pro 3-layer NavMesh:** Run **Turner et al. (2001)** 3D visibility-graph analysis across full 3D blockers (walls, sills, parapets, horizontal floor/roof slabs respecting stair holes, and cover props). Validate traversal on a **Game AI Pro 3-layer zero-teleport capsule NavMesh** (`Layer 0` terrain/1F, `Layer 1` 2F/balconies, `Layer 2` continuous sloped stair ramps) and cap max exposed sprint between cover nodes to the genre's reaction window.

## Hard Proof Gate
- Pass `caulker-3d eval --strict` (`leaks == 0`, flank-route and cover-ratio assertions green) or equivalent compiled-mesh checks: `100%` reachability across 1F, 2F, balconies, stairs, and breaches (`0` teleports), `0` drift against frozen Gate 1A portals, `≥ 2.20 m` raycast headroom, `0` wall-stair intersections, `0` coplanar faces `≤ 5 mm` apart, and `0` direct pairwise spawn-to-spawn 3D LOS hits.

## Evidence
Reserving stairwell cores before Bruls/Marson subdivision, capping 1F walls at `floor_h - slab_t - 0.01 m`, stopping guardrails at the top step, and enforcing loop-door assertions eliminated `100%` of dead-end stalls and top-landing NavMesh disconnects.
