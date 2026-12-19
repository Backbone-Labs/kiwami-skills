# Outdoor & sculpted terrain

## Trigger
An outdoor level sits on a flat plane or smooth synthetic hills, buildings only fit after flattening a pit, or paths ignore the landform.

## Trap
Bulldozing the site flat (or building on the default ground plane) destroys the landforms that frame approach, shelter flanks, and separate landmark silhouettes. The result is a box courtyard on a lawn.

## Proven Mechanism
1. **Make real ground early:** sculpt or generate a heightfield (noise, a DEM, or a Blender sculpt via the `blender-environment-kits` / `blender-sculpting` skills where available) and export it as a mesh. Block it in clay with the rest of the level.
2. **Landform-first siting:** pair beats with topography: narrows for compression, benches and spurs for settlements, basins for reveals, promontories for overlooks. Paths follow contours and switch back; they don't cut straight through hills.
3. **Structures meet slope honestly:** step foundations and plinths into the slope, let ruins tilt and sink, feather aprons to walkable grades, let roots and debris bridge the seam. Nothing floats; nothing sits in an excavated pit.
4. **Collision:** Kiwami physics collides boxes and convex hulls today (`world.addBox`, `world.addConvexHull`). Cover walkable terrain with overlapping convex patches that follow the surface; flag the missing heightfield/mesh collider upstream rather than flattening the terrain.
5. **Advanced (rarely needed):** measured LiDAR DEMs, drainage tracing, anisotropic path costs, and interest-map building siting (Emilien et al. 2012) exist for large real-world sites. Reach for them only when the brief is a real location at scale.

## Proof
Clay snaps from player height that show the landform shaping the space, compared against outdoor reference frames; walk every path and slope edge yourself and check feet and props for floating or sinking.
