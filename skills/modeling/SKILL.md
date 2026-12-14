---
name: modeling
description: Build and verify game-ready 3D silhouettes, watertight solids, modular kits, and organic/foliage assets in neutral clay at Gate 2. Use for outside-in blueprints, solid CAD clay, bevels, normals, grid snaps, LODs, and GLB optimization in any art style.
---

# Modeling (Gate 2)

Lock proportion, silhouette readability, watertight topology, and clean pivots in pure neutral matte clay before any textures, decals, or mood lighting enter the pipeline. Works identically for hyperreal and stylized art directions: if a form fails to read in uniform clay at gameplay distance, surface shaders will never save it.

## 1. Lock proportions outside-in in neutral clay

- **Start from frozen Gate 1 envelopes:** Derive every prop, vehicle, building, and foliage silhouette from the approved metric collision bounds, player eye height, and gameplay camera framing (`1 unit = 1 m`).
- **Align orthographic datums before detailing:** Register front, side, and top references to one known dimension and common mating planes; withhold an oblique angle to test 3D fit without tracing it.
- **Neutral clay only:** Inspect every asset in uniform matte clay under constant white lighting (`1 m Metric Clay` / neutral studio) with zero textures, authored albedo, emissives, or mood light.

## 2. Agent-native tool ladder (use before headless Blender)

Check [Atlas](https://kiwami-studio.pages.dev/atlas) and prefer zero-GUI CLI/code tools over hand-rolling primitive stacks or wrestling headless `bpy`:

1. **Multi-part assemblies & envelopes:** Use [BlueDraft](https://github.com/ffmad/bluedraft) (`.bp.toml` outside-in constraint solver, `proxy`/`shell`/`expanded` detail levels, fit/clearance checks) to lock spatial envelopes and joints before authoring parts.
2. **Watertight hard-surface & parametric solids:** Use [Sculta](https://github.com/wrong-nebula/sculta#readme) (`npx -y sculta-3d eval --strict`) for declarative `Sculta-Pipe` solids, semantic edge/face selectors, `clearance`/`features`/`lint`, LSCM `unwrap()`, and zero-GPU 4-view PNG/SVG previews; use [Co-Evolution](https://github.com/wrong-nebula/coevolution#readme) for multi-view metric depth + `manifold3d` sculpting and concave physics support audits.
3. **Nature, rocks & foliage:** Use [loverocks](https://github.com/wrong-nebula/loverocks) for fractured rock LOD packs, [EX3D Tree Lab](https://github.com/EX3D/treelab) or [ProcThreeTree](https://github.com/SamG-Coder/ProcThreeTree) for species-accurate trees/LODs/impostors, and `kiwami-studio/foliage` (`createFoliage()`, `curvedBlade()`) for instanced opaque leaf clusters.
4. **Offline GLB optimization & validation:** Run [`@gltf-transform/cli`](https://gltf-transform.dev/cli) (`inspect`, `validate`, `dedup`, `prune`, `weld`, `simplify`, `meshopt`, `draco`, `optimize`) on every exported mesh.
5. **Headless Blender fallback:** Reach for headless Blender (`bpy`) only when sculpted organic deformation, complex subdivision cages, or custom modifier stacks exceed the tools above.

## 3. Structural quality invariants

- **Watertight manifold solids:** Require `0` non-manifold edges or vertices, `0` degenerate triangles, consistent outward winding, and `0` unintended floating islands on every solid shell.
- **Bevel & silhouette readability:** Cut voids and openings before beveling; chamfer grazing edges so silhouettes catch light at gameplay distance in both realistic and stylized looks.
- **Intentional shading normals:** Match normal strategy to art direction — weighted/smooth-by-angle normals for bevelled hard surfaces, crisp hard edges or planar facets for stylized geometry. Never join independent curved patches across a derivative discontinuity.
- **Scale, pivots & delivery discipline:** Author at `1 unit = 1 m` with applied transforms, grounded or joint-centered pivots, simplified collision proxies matching Gate 1 envelopes, screen-size LODs, and compressed GLBs budgeted for the `≤ 2.5 MB` cold-cache initial slice.

## 4. On-demand references (1 hop deep)

Load only the reference matching the active asset class:

| Trigger | Read |
|---|---|
| Mechanical props, vehicles, weapons, multi-part assemblies, bevels, or boolean clearances | [Hard-surface and blueprints](references/hard-surface-and-blueprints.md) |
| Architectural kits, trim reuse, grid snaps, wall/slab joints, collision proxies, or GLB optimization | [Modular kits and architecture](references/modular-kits-and-architecture.md) |
| Rocks, cliffs, trees, shrubs, instanced opaque foliage, alpha overdraw, or canopy LODs/impostors | [Organic and foliage](references/organic-and-foliage.md) |

## 5. Gate 2 clay exit proof & frozen handoff contract

Deliver all four checks before advancing to Gate 3:

1. **Multi-angle neutral clay plates:** Capture orthographic front/side/top/rear, underside, edge-on, withheld oblique, and actual gameplay-camera frames in uniform clay (plus signed silhouette overlays when matching references).
2. **Topology, contact & transform receipts:** Run post-export position-weld topology checks (`0` non-manifold, `0` degenerate, `0` floating islands), pairwise contact/clearance verification, and `gltf-transform validate` + `inspect` (bounds, triangle count, node IDs, compressed GLB bytes).
3. **Collision & articulation replay:** Sweep moving parts through full travel (`0` self-clipping) and replay the Gate 1 bot against the final collision shell to verify visible edges match playable clearances.
4. **Frozen handoff to Gate 3:** Approved clay GLBs with stable part IDs, clean pivots, UV readiness, LOD chain, and collision proxies.
