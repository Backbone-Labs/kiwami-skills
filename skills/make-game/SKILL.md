---
name: make-game
description: Use when starting a browser game, taking a concept to a vertical slice or release, or when a build looks like generic engine output, box courtyards or placeholder art. Entry point for Three.js WebGPU games made with a human director, routing to one department skill at a time.
---

# Make a game like an art director, not a checklist

**Commit to this game's art direction, pull real references from minute one, stay in clay until the composition reads, and judge every change by looking at your own frames beside those references.** Every rule below exists to make you look harder, not to produce paperwork. If you can satisfy a step without looking at pixels or playing, you are doing it wrong.

1. **Reference first, in the chosen style.** Photoreal, painterly, cel/toon, retro/PS1, HD-2D, graphic and arcade are all first-class. High craft means conviction in *this* game's direction ([art-direction](../art-direction/SKILL.md)), never "does it look real?".
2. **Clay until composition is done.** Use neutral clay (`?view=clay`), or flat value/color-key blocks for graphic styles, with no textures and no final light until layout, massing, silhouettes, landmarks and camera framing stand up next to the reference frames.
3. **Verify by looking and playing.** Run the [playtest](../playtest/SKILL.md) loop after every meaningful change: snap the shots, open every image beside `refs/`, play it, fix the weakest thing. No playtest bots, no metric gates. Numbers diagnose, pixels decide.
4. **Compose, don't hand-roll.** Build on the `kiwami-studio/*` primitives (`game`, `lighting`, `materials`, `foliage`, `character`, `physics`, `audio`, `input`, `ui`) and installed blocks (`npx kiwami-studio list`). Check [Atlas](https://kiwami-studio.pages.dev/atlas), [llms.txt](https://kiwami-studio.pages.dev/llms.txt) and the SDK source before writing custom systems or guessing an API.

## Operating loop

- **Enter at the earliest affected stage** (Stage 0 for new games). **Every STOP ends your turn.** Present pictures and a playable build, not documents, and wait for approval. Only explicit autonomous end-to-end direction waives STOPs. It never waives looking.
- **Tag provenance.** Mark key decisions `ref`, `inferred` or `invented` ([art-direction](../art-direction/SKILL.md)), and list every invented one at each STOP.
- **Few artifacts.** Keep one `BRIEF.md` (one page: style bible with its medium spec and growing **Defaults** list at the top), `refs/`, and a free-form `PLAN.md` you keep current. Write nothing else unless the director asks.
- **Project setup.** `npx kiwami-studio init [--template <genre>]` wires `.kiwami/hook.mjs` and installs these skills. Strip the template's starter look before Stage 1.
- **Capture director corrections.** When the director corrects, reverts, nudges the same thing twice, or confirms a non-obvious choice, generalize it to a class-level rule with their reason (or mark it *inferred*) and propose it. Write it to `.kiwami/rules.md` only once they approve; the hook re-injects that file on every prompt.
- **Load one skill at a time** for the work in front of you:

| Work in front of you | Skill |
|---|---|
| Direction, style bible, reference board, a disputed look | [art-direction](../art-direction/SKILL.md) |
| Checking any change, before any STOP | [playtest](../playtest/SKILL.md) |
| Space, route, landmarks, terrain, interiors | [level-design](../level-design/SKILL.md) |
| Controls, camera, impact feedback | [gameplay-feel](../gameplay-feel/SKILL.md) |
| Props, kits, foliage, hero forms | [modeling](../modeling/SKILL.md) |
| Characters, viewmodels, animation | [rigging-and-animation](../rigging-and-animation/SKILL.md) |
| Surfaces, lighting, atmosphere, perf | [materials-and-lighting](../materials-and-lighting/SKILL.md) |
| HUD, prompts, menus | [ui-and-hud](../ui-and-hud/SKILL.md) |
| Sound | [audio](../audio/SKILL.md) |
| Measure a disputed cue from footage | [reference-forensics](../reference-forensics/SKILL.md) |
| Two plausible mechanisms, unclear winner | [parallel-poc-research](../parallel-poc-research/SKILL.md) |

## Stage 0: Direction & reference

Grill the director briefly, in rounds. Number each question and give a **`➡️` recommended default** for it. Skip anything already answered. In parallel, research reference games and developer talks yourself.

1. **Fantasy and hook:** genre and touchstones, mode, target devices and controls.
2. **Camera and core loop:** the moment-to-moment decision, what failure teaches, and one tempting feature you refuse to build.
3. **Slice:** which level, match or moment becomes the first playable slice, and how it represents the whole game.
4. **Art direction:** if it isn't locked, propose **three genuinely distinct directions** in words (different worlds, not palettes; one is the bold pick) and let the director choose. Then commit with conviction: name its best-in-class exemplars and write the **style bible** (3–5 target frames from at least two sources, 5 always/never rules, a 6–10 line medium spec, named style deviations with their boundaries, and a seeded **Defaults** list) at the top of `BRIEF.md`. Anything off-real not on the deviations list is a bug.

At the same time, build `refs/`: 15–40 real frames from shipped games, art books and concept breakdowns, model sheets, or location photography that match the direction, each with a one-line "what to steal" note ([art-direction](../art-direction/SKILL.md)). Translate the vibe into mechanism using [TexelAtlas](https://texelatlas.wrong.systems/), [Game Dev Cheatsheet](https://gamedev-cheatsheet.com/) and `/atlas.json`.

**STOP.** Present `BRIEF.md`, the style bible's target frames and the `refs/` contact sheet.

## Stage 1: Clay blockout & gameplay

Boot the real engine from commit 1 by cobbling together Kiwami's upgradable starting-point blocks (`createGame()`, `character`, `foliage`, `environment`, `physics`, `audio`, `input`, `hud`, and `debug-hud` behind its toggle). Blocks are meant to be used from minute 1 and customized later — never waste Stage 1 hand-rolling placeholder trees, skies, or characters, and never use a throwaway raw-Three.js prototype. Focus 100% on layout, traversal, encounters, and game feel here; visual polish comes later.

- **Camera first.** Block the hero shots from the style bible as clay compositions through the player camera *first*, then connect them into a route ([level-design](../level-design/SKILL.md)). Plans and overheads are a sanity check, never the design surface.
- **Design the world's ordinary day first.** Who used this place and why, and what processes marked it. Then repurpose it for play.
- **Shape the world, don't tile it.** Use sculpted ground, off-axis masses, real silhouettes, landmarks, compression and release, and verticality. Scale should feel right for *this* style, whether real or deliberately caricatured. `?view=clay` renders `kiwami-studio/foliage` in neutral clay automatically.
- **Tune the 3Cs by playing** ([gameplay-feel](../gameplay-feel/SKILL.md)). Wire real input, failure, restart and placeholder audio cues across the target devices.
- **Stage the genre's real flow.** Research how shipped games in the genre open, onboard, escalate and pay off. Never drop the player cold into a box.
- Nothing is frozen until the director approves the composition. Before fanning out to parallel subagents, agree on shared names, units (`+Y` up, meters) and file ownership.

**STOP.** Present the clay shots beside their reference frames, plus a playable build the director can walk.

## Stage 2: Clay form

Replace blockout masses with authored forms, still in clay ([modeling](../modeling/SKILL.md), [rigging-and-animation](../rigging-and-animation/SKILL.md)). Clay is lit by real sun, shadows and AO with zero textures, so form carries the read: model real relief (courses, recesses, cornices, structural members, fractured rock ledges), never flat slabs awaiting Stage 3 brick wallpaper. Use style-matched sources: owned or licensed kits, Blender, scans, AI generation for organic forms, and `kiwami-studio/foliage`. Characters use the stock rig unless the brief demands otherwise.

**STOP.** Present the same hero shots, now with authored forms and still in clay. Never skip or merge stages — Stage 1, Stage 2, and Stage 3 each stop for sign-off before the next begins.

## Stage 3: Surface, light & perf

1. **Surfaces under neutral light first** ([materials-and-lighting](../materials-and-lighting/SKILL.md)). Return any form defect to Stage 2. When closing the gap to a specific style, repaint your own clay or neutral frame into a look target so camera and layout already match. Add lighting and atmosphere that obey the style bible; consider `npx kiwami-studio bake` for static bounce. Bloom, neon emissives and wet floors appear only if the bible asks for them.
2. **Change the approach, not the value:** if two tweaks to the same parameter don't fix a flaw, switch approach or rebuild rather than hill-climbing a plateau.
3. **Never cheat look-dev.** Don't paste reference or concept art as a backdrop, skybox or billboard. Never ship placeholder VFX primitives.
4. **Perf budget on real hardware, production build:** GPU **≤ 8.33 ms** at 2560×1440 and mobile DPR 3, **≤ 16.6 ms** at 4K, zero playable shader-compile hitches, and a clean console. Set the cold-load target in `BRIEF.md` and stream distant content. Read [threejs-webgpu-and-streaming-traps.md](references/threejs-webgpu-and-streaming-traps.md) before optimizing draws or profiling.
5. Run [playtest](../playtest/SKILL.md) with a blind second opinion, and fix what it finds.

**STOP / ship.** Present the final shots beside the references, a playable production build, and the perf numbers.

## KEEP vs. BURN

Before editing, classify the failure.

- **Instructional miss:** the direction is right and the defect is local. Make one surgical fix, then re-snap.
- **Directional miss:** the topology, feel, silhouette or vibe is wrong. Delete the layer and rebuild it behind the same interface. Don't patch it.
- **Two failed fixes** on the same shot mean it was a directional miss.
- **Swap the base when it's wrong.** Stacked correctives are a smell. Adopt artist-grade base assets or published methods. If a prop blocks good form, change the prop. If Kiwami can't do it, patch Kiwami upstream; never shim.
- Compare only against the references and shipped work, never against your own previous build. Git holds history.
