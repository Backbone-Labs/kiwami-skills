# Organic and foliage

## Trigger
Rocks read as blobby noise spheres, trees look like crossed billboards, foliage tanks GPU time from alpha overdraw, or distant LODs pop in shape or colour.

## Trap
Displaced spheres lose geological strata and botanical branching rhythm. Large alpha-tested leaf quads overdraw the framebuffer. Switching LODs by fixed distance instead of screen size causes canopy pop.

## Proven Mechanism
1. **Rocks & cliffs:** start from scans or sculpts that match the style (Poly Haven/Fab for realism; hand-sculpted or faceted forms for stylized). Keep strata, fracture faces and overhangs readable at gameplay size; reject featureless domes in clay.
2. **Trees:** use a tree generator or asset library rather than cylinder-and-sphere trees. Hierarchical taper and natural fork angles; collision only on trunks, major limbs and rock cores.
3. **Instanced opaque leaf clusters (`kiwami-studio/foliage`):** `createFoliage(clusters, seed)` and `curvedBlade(length, width, fold)` instance curved, folded, opaque leaf blades with blended canopy normals and TSL wind/back-lighting, avoiding alpha-cutout overdraw in realistic and stylized games alike. Where alpha cards are unavoidable, trim tightly and draw opaque bark first.
4. **Screen-size LODs & impostor parity:** drive hand-over by projected screen height, not distance. Match lighting, coverage and wind phase between hero geometry and impostors.

## Proof
Clay snaps of hero rocks, trees and ground cover in the real scene beside refs, including the LOD hand-over distance; walk through it to check contact (no floating debris, no leaves through walls). GPU timing from `game.gpuMs` is a diagnostic at Stage 3.
