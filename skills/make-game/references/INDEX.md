# Field notes & ontology index

Read only the row for the work in front of you. Every reference is one hop deep and stays unloaded until triggered.

## Producer references (owned by `make-game`)

| Stage | Trigger | Read |
|---|---|---|
| 0–3 | Adjectives exist, but no testable mechanism or primary source | [Hunt primary evidence](how-to-research-craft.md) |
| 3 | Draw calls drop yet frame time rises, cold load misses its target, or choosing debug HUD / profiling / r187 WebGPU packages | [WebGPU and streaming traps](threejs-webgpu-and-streaming-traps.md) |

## Skill library

Start with [make-game](../SKILL.md). Load one skill for the work in front of you. If a sibling is absent locally, fetch its path from [llms.txt](https://kiwami-studio.pages.dev/llms.txt).

- Direction, style bible, refs/ board → [art-direction](../../art-direction/SKILL.md)
- Verify any change, before any STOP → [playtest](../../playtest/SKILL.md)
- Disputed cue → [reference-forensics](../../reference-forensics/SKILL.md)
- Competing mechanisms → [parallel-poc-research](../../parallel-poc-research/SKILL.md)
- Post-session audit → [kiwami-retro](../../kiwami-retro/SKILL.md)
- Stage 1 space and route → [level-design](../../level-design/SKILL.md)
- Stage 1 controls and camera → [gameplay-feel](../../gameplay-feel/SKILL.md)
- Stage 1 / 3 HUD, prompts, menus → [ui-and-hud](../../ui-and-hud/SKILL.md)
- Stage 1 / 3 sound → [audio](../../audio/SKILL.md)
- Stage 2 forms → [modeling](../../modeling/SKILL.md)
- Stage 2 characters and animation → [rigging-and-animation](../../rigging-and-animation/SKILL.md)
- Stage 3 surfaces, light, perf → [materials-and-lighting](../../materials-and-lighting/SKILL.md)

## Google Test & compounding rule

Only add or amend a reference note when a capable frontier agent still failed after searching the exact symptom and reading primary sources. General tutorials, link dumps, and single-game anecdotes do not belong here.

1. Extract the failed run, observed symptom, decisive mechanism, and replay check. Strip private paths, credentials, and project-specific numbers.
2. Amend the owning note rather than spawning duplicates, and delete one stale rule for every rule you add. Follow `Trigger → Trap → Proven Mechanism → Check → Evidence`, where the check is something you look at or play, not a bot or a metric gate.
3. Cap every note at **60 lines**. Keep a falsifiable check or verifiable primary source. Distinguish measured results from targets.
4. Prune superseded advice whenever a department or engine API changes, and refresh installed skills with `npx skills update`.
