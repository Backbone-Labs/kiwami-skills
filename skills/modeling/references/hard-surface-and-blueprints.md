# Hard-surface

## Trigger
A mechanical prop, vehicle, weapon, or multi-part assembly reads as a stack of floating primitives, loses silhouette clarity, clips during articulation, or breaks under boolean cuts.

## Trap
Detailing parts in isolation without an outer envelope bakes in drift and intersections. Fusing a whole assembly hides floating brackets. Joining two independent curved patches leaves a visible normal crease that extra triangles cannot fix.

## Proven Mechanism
1. **Outside-in:** block the overall envelope and silhouette against reference first (front/side reference images registered to one known dimension), then primary masses, then parts. Keep moving parts as separate named nodes with stable IDs and joint-centred pivots.
2. **Tools:** Blender (`blender-hardsurface-modeling` skill where available) for modifier-stack booleans, bevels and weighted normals. For parametric solids from code, `npx -y sculta-3d eval --strict --out part.glb --render part.png < part.pipe` (sculta-3d on npm) gives watertight CSG, clearance checks, LSCM unwrap and quick previews.
3. **Boolean, bevel & continuity discipline:**
   - Cut holes and recesses **before** bevelling; bound each bevel radius by the smallest adjacent clearance.
   - Author continuous curved shells from one cross-section with shared trim curves; never graft two independent surfaces across a tangent break.
   - Sweep each articulated joint through its full travel and check the tightest pose for interference.
4. **Baking handoff:** keep an uncompressed GLB for baking, UV hollow or decal-receiving parts before handoff, and preserve stable part names for moving pivots.

## Proof
Clay snaps at gameplay distance in the real scene beside refs, plus a turnaround and a joint-travel clip for hero assemblies. Post-export topology checks (non-manifold, degenerate, floating parts) are diagnostics that catch hidden defects; look at the flagged spots.
