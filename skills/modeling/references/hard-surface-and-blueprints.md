# Hard-surface and blueprints

## Trigger
A mechanical prop, vehicle, or multi-part assembly reads as a stack of floating primitives, loses silhouette clarity, clips during articulation, or breaks under boolean cuts.

## Trap
Detailing parts in isolation without an outer spatial envelope bakes in drift and intersections. Fusing a whole assembly hides floating brackets, while per-part watertight counts miss disconnected mounts. Joining two independent curved patches at coincident positions leaves a visible normal crease that extra triangles cannot fix.

## Proven Mechanism
1. **Outside-in assembly blueprints (`bluedraft`):** Define the outer space envelope, shared variables, parts, joints, and clearances in `.bp.toml` (`detail_level` = `proxy`, `shell`, or `expanded`) before modeling detail:
   ```sh
   bluedraft solve root.bp.toml --recursive --strict --out-svg layout.svg
   bluedraft build root.bp.toml --preflight --native-only --strict --json
   bluedraft verify-geo root.bp.toml
   ```
   Bind editable sub-parts to blueprint parameters so changing one datum updates every fastener and mating flange automatically. Keep moving parts as separate named nodes with stable IDs.
2. **Declarative watertight solids (`sculta`):** Author closed solids in `Sculta-Pipe` using semantic selectors (`vertical`, `top_rim`, `bottom_rim`, `outer_rim`) and relational placement (`on()`, `align()`) instead of fragile vertex indices:
   ```sh
   npx -y sculta-3d eval --strict --out part.glb --render part.png --draw part.svg < part.pipe
   ```
   Use built-in `clearance(a, b)`, `section(part, z)`, `features(part)` (wall thickness, bores/bosses, symmetry), `unwrap()` (LSCM UVs), `decimate()`, and `sculta lint` (pairwise contact graph: `INTERSECTING`, `CONTACT`, `NEAR_GAP`, `DISJOINT`). When lifting complex multi-view shells, use `coevolution` (`python3 coevolution/cli.py doctor` / `pipeline`) for `manifold3d` CSG + `CoACD`/`MuJoCo` support audits.
3. **Boolean, bevel & continuity discipline:**
   - Block primary masses and negative space first. Cut holes and recesses **before** beveling; bound every bevel radius by the smallest adjacent clearance and recheck wall thickness via cross-sections.
   - Author continuous curved shells from one curvature-constrained cross-section with shared trim curves and analytic/weighted normals; never graft two independent surfaces across a tangent break.
   - Sweep every articulated joint through full travel (`min` to `max`) and test interference at the tightest pose.
4. **Gate 2 → Gate 3 baking handoff (`bluedraft-baker`):** When handing hard-surface clay to offline CPU PBR/AO/decal baking (see `materials-and-lighting` / `pbr-authoring-and-baking.md`), retain an uncompressed single-buffer GLB (or decompress Meshopt + `dequantize()` pre-bake), pre-unwrap UV-less hollow or decal-receiving CAD parts (`xatlas` WASM or `sculta` LSCM `unwrap()`), and preserve stable part layer names for moving pivots.

## Hard Proof Gate
- Post-export topology audit after welding coincident seam vertices **within each solid**: `0` non-manifold edges/vertices, `0` degenerate triangles, outward winding, and `0` unintended floating islands.
- Pairwise contact graph rooted at the primary mount matches declared socket pairs at rest (`0` unexpected `DISJOINT` or `INTERSECTING` parts); full joint-travel sweep reports `0` self-intersections.
- Orthographic front/side/top/rear, underside, withheld oblique, and gameplay-camera neutral clay plates confirm silhouette fidelity and smooth normal continuity.

## Evidence
A 132-piece reversible parametric assembly reconstructed within `0.00148 mm` in a production trial; post-export weld-incidence, finite-difference seam-angle, and contact-graph audits consistently catch hidden internal edges, `> 40°` patch-boundary normal breaks, and detached sub-parts that per-part watertight checks miss.
