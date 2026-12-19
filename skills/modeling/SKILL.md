---
name: modeling
description: Use when forms read as stacked boxes, blobby or generic, silhouettes lack hierarchy, props float or intersect, or GLBs are too heavy. Sources, builds and verifies game-ready 3D forms in neutral clay at Stage 2, in any art direction, from hero props, architecture and ruins, kits, rocks and foliage to LODs.
---

# Modeling (Stage 2: Clay form)

Lock silhouette, proportion, relief and contact in neutral matte clay (`?view=clay`) before any surface work. Clay renders under the real sun, VSM shadows, traced AO and bounce with zero textures, like a studio lit-clay pass, so every form is judged by how light breaks across it. Works for every style: photoreal, painterly, toon, low-poly, PS1. If a form doesn't read in clay at gameplay distance, no shader will save it.

## 1. Start from references, not collision boxes

- Pull the matching frames from `refs/` (see [art-direction](../art-direction/SKILL.md)): silhouette, proportion, how the form sits on the ground, how it is worn or stylized.
- Work at gameplay distance through the real game camera first; turnarounds only for hero assets.
- Hero and landmark forms lead; collision follows the form, not the other way round.

## 2. Source ladder (style-matched first)

Pick sources that match the style bible: realistic scans don't belong in a cel-shaded world, and blocky low-poly kits don't belong in a photoreal one.

1. **Owned or licensed assets that fit the style:** search what the user already owns (`assets search …` where the `assets` CLI is installed), then CC0/licensed libraries (Poly Haven, Fab/Quixel, stylized kits). Kitbash and modify; don't start from zero.
2. **Blender** for sculpting, kitbash, hard-surface, retopo and UVs, via the `blender-*` skills or a Blender MCP where available. It is a first-class tool, not a last resort.
3. **AI 3D generation** for organic hero forms (statues, creatures, roots, rubble) when the user has a generator available; clean up and re-check in clay.
4. **`kiwami-studio/foliage`** (`createFoliage`, `curvedBlade`) for instanced opaque leaf clusters and ground cover.
5. **Code-built solids** (e.g. `npx -y sculta-3d eval --strict`) only for genuinely parametric hard-surface parts. Stacking primitives in code is how ruins turn into boxes.
6. **Optimize every export** with [`@gltf-transform/cli`](https://gltf-transform.dev/cli) (`validate`, `inspect`, `dedup`, `prune`, `weld`, `simplify`, `meshopt`).

## 3. Form craft

- **Silhouette first:** big masses and negative space, then secondary forms, then bevels. Chamfer grazing edges so they catch light in any style.
- **Relief, not wallpaper:** model the 3D relief that light must catch: masonry courses, window and door recesses, cornices and string courses, structural members (beams, trusses, brackets, bolts), fractured rock ledges. A flat slab waiting for a Stage 3 brick texture fails Stage 2; if the clay shot reads as cardboard, the surface pass will too.
- **Ground everything:** everything sits on, leans on, or sinks into something. No hovering, no daylight gaps, no razor-clean ground seams unless the style is graphic.
- **Fix the base, not the symptom:** adopt artist-grade base topology and published methods before adding correctives; stacked correctives are a smell. If a prop blocks good form, change the prop.
- **Architecture & ruins:** kits for repetition, plus unique hero pieces; break up with lean, settling, erosion, collapse, overgrowth and off-axis placement (see the kits reference).
- **Normals match the style:** weighted/smoothed for bevelled hard surfaces, crisp facets for low-poly or toon.
- **Hygiene where it matters:** manifold, outward-wound solids for hard-surface props and anything boolean-cut. Scans, foliage and rubble are allowed to be open or non-manifold.
- **Delivery:** `1 unit = 1 m`, applied transforms, grounded or joint-centred pivots, screen-size LODs, and a cold-load budget set per project in the brief.

## 4. Proof: look and play

Run the [playtest](../playtest/SKILL.md) loop: snap the asset in clay at gameplay distance in the real scene beside its `refs/` frames, plus a turnaround for hero assets. Name the weakest thing per frame and fix it. Walk up to it in-game to check scale and contact. `gltf-transform inspect` numbers are diagnostics, not approval.

## 5. On-demand references (one hop)

| Trigger | Read |
|---|---|
| Mechanical props, vehicles, weapons, multi-part assemblies, booleans | [Hard-surface](references/hard-surface-and-blueprints.md) |
| Architecture, ruins, kits, trims, seams, collision proxies | [Kits and architecture](references/modular-kits-and-architecture.md) |
| Rocks, cliffs, trees, shrubs, foliage overdraw, LODs/impostors | [Organic and foliage](references/organic-and-foliage.md) |
