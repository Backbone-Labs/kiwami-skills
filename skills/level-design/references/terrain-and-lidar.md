# Outdoor & LiDAR terrain

## Trigger
Any outdoor level with natural landforms — coastal cliffs, mountains, valleys, desert mesas, river gorges, forests, or islands — or any time a level sits on a flat plane or smooth synthetic noise hills.

## Trap
Hand-writing sine/fBm noise height functions in TypeScript produces smooth playdough hills with soft-serve peaks and low-poly horizon silhouettes, and bulldozing the site flat destroys the landforms that frame approach, shelter flanks, and separate landmarks. Real geology already exists for free.

## Default Go-To: Real 1 m LiDAR / DEM + Horizon Vista Skirt
Real elevation data is the **fastest, easiest default** for convincing outdoor terrain — not an advanced edge case.

1. **Pull a real DEM matching your biome:**
   - **Playable area (`1 m` native):** source a `1.0 m` USGS 3DEP airborne LiDAR tile (e.g. Kauai Na Pali / Big Sur for coastal cliffs, Sedona / Vermilion Cliffs for red-rock mesas, Cascades / Rockies for alpine ridges, Appalachian / Pacific NW for wooded valleys) or a `10–30 m` Copernicus GLO-30 / SRTM / OpenTopography DEM for non-US sites (Andes, Sri Lanka, Mediterranean, Japan), and bake it to a compact `Float32Array` (or 16-bit PNG) heightmap in `public/`.
   - **Horizon vista skirt (`3×` to `9×` wider):** pull a coarser surrounding DEM (e.g. USGS 1/3 arc-sec or Copernicus 30 m) around the playable tile so distant mountains, coastlines, and valleys continue cleanly to the frame edge from every overlook — zero cut-off world edges or low-poly math cones.
2. **Load directly with Kiwami's terrain & physics APIs:**
   - Pass the decoded `Float32Array` into `createTerrain({ width, depth, segments, height })` (use enough resolution for the playable tile — e.g. `128–256` segments — and a separate coarser vista mesh outside).
   - Call `game.level.addCollidable(terrain.mesh)` for an automatic Jolt `HeightFieldShape`, and `game.level.addCollidable(rocksAndRuins)` for exact world-space `MeshShape` trimesh collision on overhangs, boulders, and architecture.
3. **Landform-first siting:**
   - Use slope and natural drainage/ridges from the DEM to site the route: narrows and gullies for compression, natural benches and spurs for ruins or settlements, promontories for overlooks. Paths follow contours and switch back; they never cut straight through steep slopes.
   - Where a cliff face is vertical or overhangs (which a 2.5D heightfield stretches), dress the vertical seam with real scanned/authored rock meshes (`MeshShape` colliders) seated deeply into the DEM.
4. **Structures meet slope honestly:**
   - Step foundations, retaining walls, and plinths into the DEM slope; feather walkable aprons to clean grades; let roots, talus, and debris bridge the seam. Nothing floats; nothing sits in an excavated pit.
5. **When stylized or non-Earth:**
   - Even stylized worlds benefit from starting with a real DEM and stylizing/terrace-quantizing it, or sculpting a real heightmap in Blender (`blender-environment-kits` / `blender-sculpting`) rather than hand-coding 3-octave sine waves.

## Proof
Studio-lit clay snaps (`?view=clay`) from player eye height **and** an elevated overview showing real eroded ridges, gullies, and horizon landforms beside `refs/`; walk every path and slope edge yourself and verify feet, rocks, and masonry meet the terrain cleanly with zero floating or stretched cliff quads.
