---
name: make-game
description: Run a five-gate browser game production pipeline in Three.js WebGPU with a human director. Use for new game concepts, vertical slices, production gates, department handoffs, and release sign-off.
---

# Make a game in five gates

**Render real frames early, stare at your own pixels against the best shipped references in your chosen art direction, and keep pushing until every frame looks genuinely authored—never generic engine output.**

1. **See what you built:** Capture real WebGPU frames with `npx kiwami-studio snap <url> [--phone]` (desktop + portrait) and judge your own images ruthlessly—hunt generic engine tells (weak silhouettes, muddied values, floating contacts, sterile repeats, awkward framing/lens, or flat PBR roughness/razor edges when building realistic worlds) and never mask weak form or surfaces with bloom, neon emissives, or wet floors.
2. **Lock one gate at a time:** Whitebox design & feel → pure clay form → neutral-light surfaces → final light, atmosphere & 120 FPS budget. Return upstream defects to their owning gate instead of patching downstream.
3. **Compose, don't hand-roll:** Build on `kiwami-studio/*` runtime primitives (`game`, `lighting`, `materials`, `foliage`, `character`, `physics`, `audio`, `input`, `ui`) and source-owned Layer 2 blocks (`environment`, `character`, `materials`, `foliage`, `hud`, `hud-shooter`, `hud-racer`, `menu-title`, `menu-pause`, `debug-hud`). Check [Atlas](https://kiwami-studio.pages.dev/atlas) (`https://kiwami-studio.pages.dev/atlas.json`), [llms.txt](https://kiwami-studio.pages.dev/llms.txt), and [the block registry](https://kiwami-studio.pages.dev/r/registry.json) before writing custom systems.

## Operating loop

- **Enter at the earliest affected gate** (Gate 0 for new games). **Every STOP ends your turn**—present concrete visual/playable proof and wait for approval (only explicit **autonomous end-to-end** direction waives stops, never proofs).
- **Research primary sources & shipped SOTA** whenever a mechanic, control scheme, or visual question arises—never guess in a vacuum. Load only the active gate's department skill and its matching `references/*.md` (one hop deep).
- **Project setup & living plan:** Run `npx kiwami-studio init` for project-local `.kiwami/hook.mjs` wiring, and keep `PLAN.md` (`## Now`, `## Up Next`, `## Done (Recent)`) in sync with director edits.

## Three-tier studio ontology

- **Tier 0 — Producer OS & process methods:** `make-game` (this router) plus cross-cutting methods [reference-forensics](../reference-forensics/SKILL.md) (measure a disputed cue) and [parallel-poc-research](../parallel-poc-research/SKILL.md) (spike competing mechanisms).
- **Tier 1 — Seven studio departments:** One skill per craft domain. Each gate freezes a handoff contract before the next department enters.
- **Tier 2 — On-demand references (`references/*.md`):** One level deep inside each owning skill. Open [references/INDEX.md](references/INDEX.md) for producer notes.

| Department slot | Current skill | Owning gate | Frozen handoff contract |
|---|---|---|---|
| `level-design` | [level-design](../level-design/SKILL.md) | Gate 1 | Macro portals, metric collision shell, sightlines, affordance tags |
| `gameplay-feel` | [gameplay-feel](../gameplay-feel/SKILL.md) | Gate 1 | Control loop, camera response, game feel, deterministic bot run |
| `ui-and-hud` | [ui-and-hud](../ui-and-hud/SKILL.md) | Gate 1 / 4 | Screen zones, world prompts, glyphs, menus, contrast and motion |
| `audio` | [audio](../audio/SKILL.md) | Gate 1 / 4 | Gameplay feedback cues, stem mix, spatial acoustics |
| `modeling` | [modeling](../modeling/SKILL.md) | Gate 2 | Watertight clay silhouettes, orthographic proportions, topology, UVs |
| `rigging-and-animation` | [rigging-and-animation](../rigging-and-animation/SKILL.md) | Gate 2 | Skeleton, bind pose, deformation, state cycles |
| `materials-and-lighting` | [materials-and-lighting](../materials-and-lighting/SKILL.md) | Gate 3 / 4 | Neutral-light calibrated surfaces, then staged lighting & atmosphere |

## Gate 0 — Direction (Game concept grill & pillar lock)

We are making **games**, not isolated single-room demos. Interview the director in **frontier rounds** down the **game ontology dependency tree**—never asking a downstream question whose prerequisites are still open:
1. **High Concept & Mode:** Fantasy/hook, genre & reference touchstones, mode (SP/co-op/MP), target devices & controls.
2. **World, Style & Tone:** Setting, era, visual/lighting aesthetic, and audio identity *(unlocked after 1)*.
3. **Core Loop, Systems & Progression:** Moment-to-moment loop, interacting systems, and full-game progression across levels, raids, or matches *(unlocked after 1)*.
4. **Cast, Perspective & Vertical Slice:** Player character/camera (TPP / FPP / True FP / isometric), factions/enemies, and which level or match becomes the first playable slice *(unlocked after 2–3)*.
- Ask only unsettled frontier questions, numbered with a concrete **`➡️` recommended default**; skip branches already answered. **Research facts yourself** (reference games, primary dev talks, Kiwami capabilities, Atlas tools) in parallel.
- Lock settled answers into **`GDD.md`** (High Concept/Mode, World/Style/Tone, Core Loop/Systems/Progression, Cast/Perspective/Slice, primary references, Vibe → Mechanism table) and **`CONTEXT.md`** (Domain Model & Ubiquitous Language: canonical names for factions, units, zones, mechanics, states, invariants, and key decisions).
**Admit** primary developer accounts of mechanics, timestamped play footage for decisions and timing, and user constraints. Exclude mood boards and visual target collection. Read [how-to-research-craft.md](references/how-to-research-craft.md) if adjectives lack testable decisions.

1. Cite a primary developer rationale and a timestamped shipped sequence showing its gameplay consequence.
2. Lock the **game ontology & mechanical thesis** in `GDD.md`: world, style, characters, mode (SP/MP), progression across levels/matches, who acts, under what pressure, what separates two plausible choices, and what failure teaches.
3. Specify **three interacting core systems** (input, rule, readable response, cost), one moment where all three collide, and one tempting cut you refuse to build.
4. State **one line of anti-cliché aesthetic direction** tied to that moment, and write a **Location Scout / Architect Brief** in pure physical, architectural, and cinematographic language (materials, light provenance, load paths, lens/eye height) — never prescribe a shader/post-FX checklist upfront.
5. Translate intent into technique (**vibe → mechanism**) using [Game Dev Cheatsheet](https://gamedev-cheatsheet.com/), [TexelAtlas](https://texelatlas.wrong.systems/), and [`/atlas.json`](https://kiwami-studio.pages.dev/atlas.json): name the cue, the Three.js WebGPU mechanism, the owning gate, and the test that could falsify it.
6. Define how the playable vertical slice represents the real game (target devices/controls, level/match flow, and explicit kill/pivot criteria), and record the shared vocabulary and invariants in `CONTEXT.md`.

**STOP —** Confirm shared understanding on `GDD.md` and `CONTEXT.md` before scaffolding or sourcing art.

## Gate 1 — Design & feel in a metric whitebox (Graybox vertical slice)

**Admit** blockout commentary, input timing, movement traces, maps, and measured terrain. Exclude model detail, textures, mood light, and art references. Route layout to [level-design](../level-design/SKILL.md), motion/camera to [gameplay-feel](../gameplay-feel/SKILL.md), game UI and HUD to [ui-and-hud](../ui-and-hud/SKILL.md), and gameplay cues to [audio](../audio/SKILL.md).

- **Boot on the real engine from commit 1.** "Graybox" means untextured clay/grid geometry—never bypassing `createGame()` or `kiwami-studio/*` primitives (`character`, `lighting`, `audio`, `physics`) and UI blocks (`hud*`, `menu-*`, `debug-hud`) with throwaway raw Three.js or bare `createCharacterBody` capsules. Use `kiwami-studio/character`'s default rig and 68-bone FPS viewmodel arms directly in Gate 1; never author or skin custom arms or bodies during graybox. Keep `debug-hud` mounted behind its toggle from the first playable frame.
- Run the smallest playable loop on a world-space **1 m** grid. Lock eye height, body bounds, step, reach, acceleration, and stopping distance before sizing spaces.
- Tag semantic affordances in world geometry and spatial queries (cover heights, traversable lips, hazards, objectives, landmarks).
- Wire real input, physics, audio cues, failure, and restart across target devices (pointer lock, controller, touch, audio unlock).
- Stage sightlines so players see the problem before committing and read recovery routes in motion.
- **Design real genre-appropriate level/match flow, never drop the player cold into a box.** Research how shipped games in the genre open, stage, onboard, escalate, and pay off (using live title framing, in-engine arrival/briefing/cutscene beats, landmark sightlines, and interlocking routes wherever the genre calls for them).
- **Single deterministic clock `t`:** Drive all animated systems (waves, foliage wind, traffic, particles, camera sweeps) from one deterministic time parameter `t` so headless Chromium / Playwright can step and inspect exact frames for QA and 4K capture.
- **Pre-fanout contract:** Before fanning out independent surfaces to parallel subagents, freeze shared dimensions, coordinate datums (`+Y` up, meters, `y = 0`), material slot names, and pivot names, and give each subagent exclusive file ownership.
- Build a deterministic playtest bot driving real inputs and collisions (no teleporting or skipped hazards). Save seed, input trace, event times, and replay a win, a deliberate failure, and a restart.

### Gate 1A — Macro world shell (required for every game)

Research real-world scale and what makes great spatial design for *this* genre first. Block the full macro journey, exterior approach/context, and pacing bubbles before detailing any room. Traverse at game speed and freeze shared portals (position, heading, aperture, grade, crossing speed, reveals).

**STOP & walk —** Deliver macro blueprints/site plan, playable shell, controls, and route trace. Wait for macro scale & portal approval before zooming into interiors.

### Gate 1B — Bubble-by-bubble zoom-in

Build one space between frozen portals at a time. Rehearse approach, choice, failure, recovery, and exit, then replay the full route. Reopen 1A if a portal must move.

**STOP —** Deliver a playable link or launch steps, controls, bot receipt, and an uncut run. Wait for layout and feel sign-off.

## Gate 2 — Form & silhouette in pure clay

**Admit** real-world object photos, dimensions, construction breakdowns, and motion studies. Route rigid, modular, and organic/foliage forms to [modeling](../modeling/SKILL.md) and articulated rigs to [rigging-and-animation](../rigging-and-animation/SKILL.md).

- Start with one hero asset at gameplay distance. Align front, side, and top orthographic datums and reconcile conflicting proportions before detailing.
- Build watertight solids from load-bearing masses and negative space down to joints and bevels.
- Render strictly in uniform neutral clay—no textures, authored albedo, emissives, or mood lighting. Inspect all sides, edge-on profiles, and actual playable framing.
- Verify topology, UV readiness, rig deformations, and replay the Gate 1 bot against the approved collision shell.
- When replacing default character or FPS weapon meshes, attach them to the installed `character` rig and `viewmodel.ts` framing (independent narrow viewmodel FOV, lower-right shoulder-pocket hip anchor, and optic eye-relief alignment)—verify hip and ADS framing side-by-side against gameplay references before advancing.

**STOP —** Present clay turnarounds, matched silhouettes, and rig/collision checks. Wait for form approval.

## Gate 3 — Surface & material in a neutral studio

**Admit** surface references matching the approved art direction. Route surface authoring to [materials-and-lighting](../materials-and-lighting/SKILL.md). Lock geometry, camera, and exposure under neutral white calibration light with no fog, bloom, or colored lights. **Never cheat look-dev** by pasting reference or concept art as a flat background, backdrop, skybox, or billboard—decompose into real 3D terrain, geometry, materials, and lighting. Return any form defect to Gate 2.

- **Stylized / toon / cel** — lock approved color shapes and value bands; sweep a key light across moving forms to verify band transitions, line stability, and silhouette clarity at native resolution (do not apply a PBR micro-normal noise floor).
- **PBR** — use measured scans, zero-Blender CPU baking, or calibrated six-view projections with de-lit albedo, UV utilization **≥ 75%**, linear ORM packing, and exported multi-scale tangent normals (**p95_tilt_deg ≥ 8°** on intended relief; flat `#8080FF` fails).
- **Other styles** — validate on a held-out camera angle under neutral light.
- **Ruthless per-prop visual review, Slop-Tell Hunt & VFX discipline.** Before advancing past Gate 2/3, inspect close-up 1:1 shots of every visible hero prop AND a narrow portrait phone viewport alongside desktop stills. Run an explicit **Slop-Tell Hunt** matched to your chosen art direction (weak silhouettes, muddied value grouping, floating contacts, sterile repeats, wrong eye-height/lens, and—for PBR—uniform roughness or razor-sharp 90° edges) and fix **camera framing & focal length before touching shaders**. Never ship placeholder VFX primitives (`Dodecahedron`/`Sphere` debris or blurry 2D Perlin blobs) — use style-matched authored/captured flipbooks or particle sheets.
- **STOP —** Present neutral-light macros and style-specific proofs (UV, normal, and channel plates for PBR). Wait for surface approval.

## Gate 4 — Lighting, atmosphere, streaming & performance

Recheck prompt visibility and contrast under final lighting with [ui-and-hud](../ui-and-hud/SKILL.md). **Only now** admit cinematic mood and lighting stills. Stage locked forms and materials to establish value grouping, focal contrast, depth, and motion readability — **quality ≠ bloom, neon emissive materials, or wet floors** (only use bloom, emissives, or wet reflections when the art direction explicitly demands them). Verify hybrid GI through occlusion changes (lit, indirect-only, contact shadows).

1. Compile and partition assets offline. Cold-cache transfer through the first playable frame must be **≤ 2.5 MB**; stream distant cells ahead of traversal. Read [threejs-webgpu-and-streaming-traps.md](references/threejs-webgpu-and-streaming-traps.md) before optimizing draws, choosing r187 WebGPU packages, or wiring tuning/profiling (`blocks/debug-hud`).
2. Build for production. Confirm WebGPU, native DPR, 4× MSAA, and zero console, CSP, or GPU errors.
3. Time an uncontended production run on real hardware: GPU p95 **≤ 8.33 ms** at 2560×1440 and mobile DPR 3 (1170×2532 or landscape), **≤ 16.6 ms** at 3840×2160, with zero playable shader-compile hitches.
4. Replay the Gate 1 bot and run independent blind critique against external shipped work between polish passes (read [blind-forensic-critique.md](references/blind-forensic-critique.md)). Resolve all Critical and Major gaps.

**STOP —** Present the playable production build, comparative plates, bot replay, and hardware timing evidence. Ship only after human sign-off or explicit end-to-end authorization with passing proof.

## Kill / pivot discipline (`KEEP vs. BURN`)

Classify every failure **before editing**. Keep verified harnesses, interfaces, and approved upstream gates; burn only the failed layer.

- **Instructional Miss** — right direction, localized defect. Apply one surgical fix, replay the failing case, and check neighbors for regressions.
- **Directional Miss** — wrong topology, feel, silhouette, or vibe. Patching is forbidden: delete the offending layer and rebuild from first principles behind the same interface.
- **2-Failed-Fixes Flip Rule** — two failed surgical fixes or a sweep with 0% feasible candidates forces a Directional Miss.
- **External SOTA only** — benchmark exclusively against external shipped work. Use Git for history; maintain one canonical live path with no legacy comparison toggles or self-scored wins.
