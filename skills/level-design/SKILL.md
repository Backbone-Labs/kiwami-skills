---
name: level-design
description: Design, scale, blueprint, and verify playable 3D game spaces at Gate 1 across any genre. Use for genre spatial research, real-world scale budgeting, 1:500/1:200 site blueprints, macro world shells (Gate 1A), bubble zoom-in (Gate 1B), sightlines, terrain, or interior blockouts.
---

# Level design (Gate 1)

Treat every level as a **systems arena**—the physical instrument where the game's core mechanics, camera, traversal, AI/opponents, and pacing collide—rather than a walkable diorama or isolated prop box. Every genre (FPS, stealth, RTS, racer, fighting game, open-world sim) follows this same **macro-to-micro** discipline: discover what makes great space for *this* genre from primary sources, establish real-world 2026 scale before placing geometry, and prove playable structure in **1 m Metric Clay** before art, textures, or mood light enter the pipeline. If a player hesitates, snags, bypasses the core loop, or gets lost in clay, the defect is structural.

## 1. Research the genre and real-world footprint first

Before drawing a plan or placing a brush, ground the space in three primary sources for *this specific genre and setting*:

1. **Real-world footprints & plans:** Measure actual architectural, urban, road, or geographic dimensions (square footage, street/corridor widths, compound perimeters, approach distances, elevation change) so the world reads at authentic 2026 scale.
2. **Primary genre craft:** Study GDC talks, designer postmortems, and blockout breakdowns explaining how *this genre* structures sightlines, circulation, risk/reward, and player agency.
3. **Shipped SOTA pacing:** Measure how top shipped games in *this genre* stage arrival/context, alternate tension and release, and connect playable zones.

**Done when:** You have written a concise **Spatial Research Brief** containing real-world target dimensions, 2–3 genre spatial invariants from primary sources, and how the game's core systems must collide in space.

## 2. Lock player, camera & simulation metrics

Derive every architectural and arena dimension from the active controller, camera, and simulation envelopes—never guess room or lane sizes:

- **Envelopes:** body/vehicle/unit bounds, eye/camera heights and FOV or altitude, step-up/slope/jump/mantle limits, turn radius, acceleration, and braking distance at cruise and top speeds.
- **Genre-derived ratios:** clear headroom and doorway/corridor widths with camera clearance; low vs. high cover heights (shooter/stealth), chokepoint army-widths and high-ground vision spans (RTS), track width and braking-to-apex sightlines (racer), or stage width and corner-pressure bounds (fighter); plus `d = v × t_decision` reaction margins.
- **Shared semantic affordances:** tag cover class, climbable lips, hazards, lanes/apexes, objectives, and landmarks directly in world geometry and spatial queries so the bot, AI, and debug views read one source of truth.

## 3. Gate 1A — Macro Blueprint & World Shell (mandatory)

Resolve world scale, surrounding context, and system topology before detailing any single room or arena:

1. **Separate encounter density from macro world scale:** Keep the active play zone tight and dense while framing it inside real-world approach routes, exterior perimeter/grounds, monumental proportions, and low-detail surrounding context/horizon massing (never shrink a real location into a single-building yard out of geometry-budget fear).
2. **Draw two visual blueprints before blocking 3D geometry:**
   - **`1:500` Macro Site Plan:** full world footprint with metric scale bar, arrival/approach, exterior perimeter, surrounding urban/geographic context, and macro landmark sightlines.
   - **`1:200` Circulation & Systems Diagram:** golden path, risk/reward alternate/flank lanes, **pacing bubbles** (*compression*, *encounter/decision*, *overlook/decompression*), and explicit callouts showing where the game's core systems collide.
3. **Block the full macro world shell in 1 m Metric Clay:** Author watertight 1:1 render/collision solids on a world-space **1 m** metric grid in neutral matte clay (zero textures, albedo, emissives, or mood light). Check [Atlas](https://kiwami-studio.pages.dev/atlas) first—use [caulker-3d](https://github.com/wrong-nebula/caulker#readme) (`npx -y -p caulker-3d caulker-3d`) for watertight brush shells, built-in leak/reachability/cover assertions, voxel navmesh checks, and zero-GPU 4-view PNG/SVG blueprints. Reject non-manifold gaps, floating corners, and near-coplanar overlaps (`≤ 5 mm`) immediately.
4. **Adversarial macro stress-test:** Attack the blueprint and shell as a ruthless optimizing player. Answer in writing: *What is the dominant degenerate strategy? What lets a player skip or trivialize the interesting game? Where do core systems fail to collide?* Fix structural exploits in the macro topology now.
5. **Traverse & freeze portals:** Traverse the full critical path at actual game speed, then freeze every shared **portal** (world transform, clear aperture, grade, crossing speed, and sightline).
6. **STOP for human Gate 1A review & shell walk:** Present the Spatial Research Brief, `1:500` & `1:200` blueprints, adversarial stress-test findings, and playable macro clay shell. Obtain macro scale and portal sign-off before entering Gate 1B.

## 4. Gate 1B — Bubble-by-Bubble Zoom-In

1. Solve one space between frozen portals at a time: approach, **privileged perspective** on the problem, tactical choice, failure/recovery route, and exit.
2. Verify at **eye height in motion** across every active posture, camera mode, and approach-speed extreme—never sign off from overhead views alone, and never hijack camera control to explain space.
3. Replay the full route after each bubble. If a frozen portal must move, explicitly reopen Gate 1A.

## 5. On-demand references (1 hop deep)

Load only the reference matching the active spatial problem:

| Trigger | Read |
|---|---|
| Real-world scale budgeting (3-ring model), `1:500` / `1:200` blueprints, pacing bubbles, or adversarial degenerate-strategy stress-testing | [Macro scale and blueprints](references/macro-scale-and-blueprints.md) |
| Outdoor level, 1 m LiDAR DEM, roads, settlements, plinths, or feathered aprons | [Terrain and LiDAR siting](references/terrain-and-lidar.md) |
| Hollow multi-floor buildings, stairwells, breach/stealth/dungeon loops, or CQB cover | [Interior and modular blockout](references/interior-and-modular-blockout.md) |
| Map connects overhead but fails at eye height; leading lines, landmarks, or affordance readability | [Spatial communication](references/spatial-communication.md) |

## 6. Gate 1 exit proof & frozen handoff contract

Deliver all four checks before advancing to Gate 2:

1. **Deterministic bot traversal:** Replay real inputs and collisions (zero teleports) across approach-speed extremes, win, deliberate failure, and restart. Assert `0%` stuck rate on critical paths, positive decision-to-input margins, and zero portal drift.
2. **Visibility & NavMesh verification:** Verify 3D visibility-graph / NavMesh reachability across all playable zones, active posture/camera sightlines, grounded corners, clear headroom, and zero brush leaks or Z-fighting (`≤ 5 mm`).
3. **1 m Metric Clay plates:** Capture eye-height plates at **first cue** and **last viable input**, plus `1:500` / `1:200` blueprint overlays or cutaway overviews.
4. **Frozen handoff to Gate 2:** Macro portals, metric collision shell, verified sightlines, and semantic affordance tags.
