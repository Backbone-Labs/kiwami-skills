# Kits and architecture

## Trigger
An environment kit cracks at seams, flickers with Z-fighting, bloats draws and bytes, snags the player, or reads as a sterile factory-fresh grid (especially for ruins, villages, caves, or anything old).

## Trap
Unique one-off rooms multiply cost; flush coplanar faces Z-fight; arbitrary pivots break snapping. The opposite trap is worse for craft: a perfectly snapped 90° kit with no breakup reads as a box world, whatever the reference says.

## Proven Mechanism
1. **Kit contract:** consistent module sizes and pivots (bottom-corner or centreline, applied scale, uniform facing) so pieces snap and rotate cleanly.
2. **Real joints:** recessed or chamfered joints instead of overlapping coplanar faces; cap walls below slabs; close exposed backsides so light and sightlines don't leak.
3. **Breakup and age (the craft half):** mix kit pieces with unique hero pieces; rotate and offset off-axis; let walls lean, settle and crack; collapse sections into rubble; let roots, vines, moss, sand or snow overgrow per the style bible. Vary with transforms and mirrored variants rather than duplicated unique geometry.
4. **Collision:** keep walkable and camera-boom collision clean so movement glides without snagging; use simplified hulls or collision meshes appropriate to the form (see `make-game/capabilities.md` or installed `kiwami-studio` types). Detailed visual micro-relief never needs matching collision.
5. **Optimize with `@gltf-transform/cli`:**
   ```sh
   gltf-transform validate kit.glb
   gltf-transform optimize kit.glb kit.opt.glb --texture-compress webp
   ```
   Use `simplify --ratio <r> --error <e> --lock-border true` for LODs without tearing seams; keep named nodes runtime code addresses (`--join-named false`).

## Proof
Clay snaps of straight runs, corners, stacked floors and the broken/overgrown hero areas beside their refs; walk along every wall and through every opening to feel snags.
