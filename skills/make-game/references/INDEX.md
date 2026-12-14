# Field notes & ontology index

Read only the row for the current gate. Every reference is one hop deep and stays unloaded until triggered.

## Tier 0 — Producer references (owned by `make-game`)

| Gate | Trigger | Read |
|---|---|---|
| 0–4 | Adjectives exist, but no testable mechanism or primary source | [Hunt primary evidence](how-to-research-craft.md) |
| 4 | Draw calls drop yet frame time rises, cold load exceeds 2.5 MB, or choosing debug HUD / profiling / r187 WebGPU packages | [WebGPU and streaming traps](threejs-webgpu-and-streaming-traps.md) |
| 4 | A hero still looks good, but motion cues fail or GPU timing is unverified | [Blind forensic critique](blind-forensic-critique.md) |

## Composable skill library (3-tier ontology)

Start with [make-game](../SKILL.md). Load one process or department skill for the active gate. If a sibling is absent locally, fetch its path from [llms.txt](https://kiwami-studio.pages.dev/llms.txt).

- Tier 0, disputed cue → [reference-forensics](../../reference-forensics/SKILL.md)
- Tier 0, competing mechanisms → [parallel-poc-research](../../parallel-poc-research/SKILL.md)
- Tier 0, post-session audit → [kiwami-retro](../../kiwami-retro/SKILL.md)
- Tier 1 (`level-design`, Gate 1) → [level-design](../../level-design/SKILL.md)
- Tier 1 (`gameplay-feel`, Gate 1) → [gameplay-feel](../../gameplay-feel/SKILL.md)
- Tier 1 (`ui-and-hud`, Gate 1 / 4) → [ui-and-hud](../../ui-and-hud/SKILL.md) for HUD layout, world cues, glyphs, meters and menus
- Tier 1 (`audio`, Gate 1 / 4) → [audio](../../audio/SKILL.md)
- Tier 1 (`modeling`, Gate 2) → [modeling](../../modeling/SKILL.md)
- Tier 1 (`rigging-and-animation`, Gate 2) → [rigging-and-animation](../../rigging-and-animation/SKILL.md)
- Tier 1 (`materials-and-lighting`, Gate 3 / 4) → [materials-and-lighting](../../materials-and-lighting/SKILL.md)

## Google Test & compounding rule

Only add or amend a reference note when a capable frontier agent still failed after searching the exact symptom and reading primary sources. General tutorials, link dumps, and single-game anecdotes do not belong here.

1. Extract the failed run, observed symptom, decisive mechanism, and replay check. Strip private paths, credentials, and project-specific numbers.
2. Amend the owning note rather than spawning duplicates. Follow `Trigger → Trap → Proven Mechanism → Hard Proof Gate → Evidence`.
3. Cap every note at **60 lines**. Keep a falsifiable check or verifiable primary source. Distinguish measured results from targets.
4. Prune superseded advice whenever a department or engine API changes, and refresh installed skills with `npx skills update`.
