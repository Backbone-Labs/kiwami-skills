# Kiwami Skills

The game studio for your agents. Studio-grade skills for building world-class 3D browser games with Three.js and WebGPU.

## Install

```sh
npx skills add Backbone-Labs/kiwami-skills
```

Runs with [Node.js](https://nodejs.org/) (v18+) — no global install required. Works with Claude Code, Codex, Cursor, Windsurf, and any coding agent that supports the `skills` standard.

## Start a game

Once installed, give your agent a one-line idea:

> Use make-game to build a stylized downhill glider game through terraced coastal cliffs.

Your agent runs five separated studio gates — pausing for your review between each stage unless you ask for an autonomous end-to-end run:

| Gate | What you review |
|---|---|
| **0 · Pre-Production** | One-page pitch, core player decision, visual direction, and technical constraints |
| **1 · Graybox Vertical Slice** | Playable 1 m blockout with real controls, sound, and automated traversal proof |
| **2 · Neutral Clay** | Silhouettes, modular kits, and rigs reviewed in neutral clay before textures |
| **3 · Neutral Surface** | Materials, textures, and look-dev verified under calibrated neutral light |
| **4 · Lighting & Performance** | Final mood lighting, atmosphere, audio mix, and measured WebGPU frame timings |

## What's inside

| Tier | Skills | Role |
|---|---|---|
| **Producer OS** | [`make-game`](skills/make-game/SKILL.md) | Routes the five gates, frozen handoffs, and keep-vs-burn discipline |
| **Research & Verification** | [`reference-forensics`](skills/reference-forensics/SKILL.md), [`parallel-poc-research`](skills/parallel-poc-research/SKILL.md), [`kiwami-retro`](skills/kiwami-retro/SKILL.md) | Measure primary references, spike competing techniques, audit shipped sessions |
| **Studio Departments** | [`level-design`](skills/level-design/SKILL.md), [`gameplay-feel`](skills/gameplay-feel/SKILL.md), [`modeling`](skills/modeling/SKILL.md), [`rigging-and-animation`](skills/rigging-and-animation/SKILL.md), [`materials-and-lighting`](skills/materials-and-lighting/SKILL.md), [`audio`](skills/audio/SKILL.md), [`ui-and-hud`](skills/ui-and-hud/SKILL.md) | Focused craft skills with one-hop `references/*.md` workflows and agent-native tools |

## Links

- **Website & overview:** https://kiwami-studio.pages.dev
- **Skills:** https://kiwami-studio.pages.dev/skills
- **Blocks:** https://kiwami-studio.pages.dev/blocks
- **Atlas (external 3D tools):** https://kiwami-studio.pages.dev/atlas
- **For agents:** https://kiwami-studio.pages.dev/llms.txt · https://kiwami-studio.pages.dev/atlas.json · https://kiwami-studio.pages.dev/r/registry.json
