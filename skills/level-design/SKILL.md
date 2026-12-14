---
name: level-design
description: Block out and verify playable level geometry at Gate 1 before art begins. Use for player metrics, 1 m metric grayboxes, sightlines, pacing bubbles, spatial communication, outdoor terrain, or interior blockouts.
---

# Level design (Gate 1)

Author and prove playable spatial structure in pure metric clay before any art, textures, or mood lighting enter the pipeline. **Every genre—FPS, stealth, RTS, racer, fighting arena, or open world—uses this macro-to-micro process; never skip Gate 1A or compress a real-world location into a dollhouse.** Before placing a single brush, research what makes a great level for *this specific genre* (real-world spatial scale, shipped precedents, how the game's core systems push against space, and what degenerate shortcuts would break the experience). If a player hesitates, snags, bypasses the game, or gets lost in graybox, the defect is structural—never an art problem.

## 1. Lock player metrics before placing geometry

Measure the active controller's physical envelopes first and derive every architectural dimension from them:

- **Body & eyes:** capsule radius `R`, standing height, crouched height, standing and crouched eye heights.
- **Traversal:** step-up height, max walkable slope, jump distance/height, mantle/climbable lip height, turn radius, acceleration, and braking distance at cruise and sprint/top speeds.
- **Architectural derivations:** clear headroom (`≥ 2.20 m` for humanoids), doorway and corridor widths with camera clearance, low cover (crouched protection + standing peek) vs high cover (standing protection), and sightline-to-braking distance margins.
- **Shared semantic affordances:** tag cover class, climbable edges, hazards, lanes/apexes, objectives, and landmarks directly in world geometry and spatial queries so the bot, AI, and debug views read one source of truth.

## 2. Build in 1 m Metric Clay with watertight solids

- Render floors and walls on a world-space **1 m** metric grid in neutral matte clay (`1 m Metric Clay` WebGPU dev view — zero textures, authored albedo, emissives, or mood light). Keep render and collision blockout geometry 1:1.
- Check [Atlas](https://kiwami-studio.pages.dev/atlas) before writing custom level tooling: use [caulker-3d](https://github.com/wrong-nebula/caulker#readme) (`npx -y -p caulker-3d caulker-3d`) to script watertight solid brushes with built-in leak/reachability/cover assertions, voxel navmesh checks, zero-GPU 4-view PNG/SVG previews, and `.glb`/`.map`/`.tscn`/`.usda` export.
- Reject non-manifold gaps, floating corners, and near-coplanar overlaps (`≤ 5 mm`) during blockout rather than deferring cleanup to Gate 2.

## 3. Universal macro-to-micro layout (Gate 1A → Gate 1B)

### Gate 1A — Macro World Shell (mandatory — no "single-area" bypass)

1. **Lock true real-world / genre scale first.** Measure real precedents (square footage, exterior grounds, approach distance, sightline spans) and draw a macro site plan / circulation blueprint showing how the game's systems interact across zones before building rooms.
2. Block the full journey first—including approach/context outside the core space. Alternate **pacing bubbles**: tight compression (narrows, doorways, ridges), active encounter/traversal arenas, and decompression overlooks.
3. Anchor the golden path with early macro landmark sightlines and pair main lanes with deliberate risk/reward side or flank routes. Stress-test the macro plan adversarially: try to break it with the easiest degenerate shortcut before committing.
4. Traverse the full critical path at actual game speed. Freeze every shared **portal** (world transform, clear aperture, grade, crossing speed, and sightline).
5. **STOP for human macro review & shell walk** — get real-world scale, blueprint, and portal sign-off before entering per-bubble work.

### Gate 1B — Per-bubble zoom-in

1. Solve one space between frozen portals at a time: approach, **privileged perspective** on the problem, tactical choice, failure/recovery route, and exit.
2. Rehearse both standing and crouched sightlines, cover transitions, and recovery loops without hijacking camera control.
3. Replay the full route after each bubble. Reopen Gate 1A if a frozen portal must move.

## 4. On-demand references (1 hop deep)

Load only the reference matching the active level's spatial problem:

| Trigger | Read |
|---|---|
| Outdoor level, 1 m LiDAR DEM, roads, settlements, plinths, or feathered aprons | [Terrain and LiDAR siting](references/terrain-and-lidar.md) |
| Hollow multi-floor buildings, stairwells, breach/stealth/dungeon loops, or CQB cover | [Interior and modular blockout](references/interior-and-modular-blockout.md) |
| Map connects overhead but fails at eye height; leading lines, landmarks, or affordance readability | [Spatial communication](references/spatial-communication.md) |

## 5. Gate 1 exit proof & frozen handoff contract

Deliver all four checks before advancing to Gate 2:

1. **Deterministic bot traversal:** Replay real inputs and collisions (zero teleports) across approach-speed extremes, win, deliberate failure, and restart. Assert `0%` stuck rate on critical paths, positive decision-to-input margins, and zero portal drift.
2. **Visibility & NavMesh verification:** Verify 3D visibility-graph / NavMesh reachability across all playable zones, standing + crouched sightlines, grounded corners, clear headroom, and zero brush leaks or Z-fighting.
3. **1 m Metric Clay plates:** Capture eye-height plates at **first cue** and **last viable input**, plus top-down or cutaway overviews.
4. **Frozen handoff to Gate 2:** Macro portals, metric collision shell, verified sightlines, and semantic affordance tags.
