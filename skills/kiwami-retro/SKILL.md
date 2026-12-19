---
name: kiwami-retro
description: Use after a Kiwami game-making session ends to audit it independently, starting with whether the agent actually looked at its pixels. Reads the raw transcript, project diff and proof artifacts, and produces a four-surface RETRO.md report plus scrubbed GitHub issue drafts.
---

# Kiwami retro

## Step 0. Check independence

Before any analysis, inspect this thread's history. If you built or edited the game being analyzed in this current thread/session, **refuse the audit here**. Immediately say exactly: "I built/edited this game in this thread, so running the audit here would bias the report. Start a fresh thread and paste the prompt below." Then output one ready-to-paste fenced handoff prompt filled with the actual `pwd`, current thread/session ID (check `$BB_THREAD_ID`), exact transcript path, git branch, and full HEAD SHA. Locate a transcript that exists on disk: check the current BB thread record, the newest matching Claude Code `.jsonl` under `~/.claude/projects/`, Codex session logs, or Antigravity `transcript.jsonl`. Print the resolved path; if none exists, state "transcript path: unavailable; attach or paste the export". Never invent a path or ID. The handoff prompt must say: "Invoke /kiwami-retro (read its SKILL.md) in this fresh thread. Audit the completed game-making session in project directory: <absolute path>. Source thread/session ID: <actual ID or unavailable>. Transcript: <actual path or attach/paste export>. Git branch: <branch or unavailable>. HEAD SHA: <full SHA or unavailable>. Read the raw chat, tool calls, project diff, refs/ board, and rendered captures, then write RETRO.md and the scrubbed triage report."

Proceed only in a separate, fresh thread that did not author the game.

## 1. Gather the record

Collect three sources before judging any friction; treat the author as someone trying to ship a great game, not as a bug hunter.

1. **Raw transcript & tool calls** · read the supplied Claude Code JSONL, Codex log, Antigravity `transcript.jsonl`, or exported transcript, including tool inputs and outputs. Follow linked parts when present. State the source and coverage window; mark missing tool output as unknown.
2. **Project file tree & git diff inventory** · inspect the dogfood project's file tree, `package.json`, and git history/diff. Measure the ratio of `kiwami-studio/*` SDK imports and source-owned `blocks/*` against hand-rolled runtime boilerplate, and flag heavily rewritten blocks or reinvented primitives.
3. **Visual record on disk:** open the actual `refs/` board, style bible, clay and lit snaps, and recordings rather than trusting prose claims. Audit the craft loop:
   - **Refs at minute one:** was a reference board of real target frames built at Stage 0, before blocking out? Or did the agent build from adjectives?
   - **Looked at its own pixels:** did it open its snaps beside `refs/` and name concrete defects (shot · region · problem · reference · fix), then fix them? Or did it judge from code, metrics, or unit tests?
   - **Played it:** did anyone actually play the build, or only read numbers?
   - **Style conviction:** does the result commit to the chosen art direction, or drift into generic engine output?
   - **Composition:** did layouts follow the reference (organic, terrain-driven where the refs are), or collapse into box rooms and grid courtyards?
   - **Cheated look-dev / diorama collapse:** reference or concept art pasted as a flat background, skybox, or billboard instead of real 3D, or getting stuck on an early hack instead of invoking `KEEP vs. BURN`.
   - **Non-player-facing burn:** time spent on bots, test harnesses, plans, and paperwork that no player will see. Treat it as a defect, not as rigour.

## 2. Build the evidence ledger & turn burn map

Create a compact evidence ledger with transcript line numbers, message IDs, or timestamps for every material observation. Trace each stage (0–3), when references entered, human decisions, and whether each stage was judged by looking at frames or by proxies.

Classify every friction point into its true owning surface (distinguishing product defects from local environment issues and normal game-design choices):

| Surface | What belongs here |
|---|---|
| **Composable Skills** (`skills/*`) | Which skill was loaded, skipped, misapplied, lacked a decisive rule, or pushed the agent into non-player-facing work |
| **SDK Primitives** (`kiwami-studio/*`) | Runtime, WebGPU, physics, character, input, audio, or UI API friction, type gaps, or bugs |
| **Source-Owned Blocks** (`blocks/*`) | Heavy per-game rewrites, wiring friction, or repeated game code signaling a new block |
| **Tool Atlas** (`/atlas`, `atlas.json`) | Missing external tools, wrong recommendations, or undocumented setup traps |

Record a **Turn / Retry Burn Map** ranking the **top 3 time sinks** (retries, dead-end loops, asset or build churn) with transcript spans, retry counts, root surface, and concrete leverage to eliminate each sink.

Apply the Google Test in [INDEX.md](../make-game/references/INDEX.md) to candidate field notes. Only propose a note when a capable agent still failed after primary-source research; record the failed approach, primary sources consulted, working mechanism, and replay check.

## 3. Write `RETRO.md` and present the triage report

Write a standardized `<project>/RETRO.md` (for cross-project comparison over time) and print a concise summary in chat using these exact sections in order:

1. **Session Snapshot** · game target, stages completed, coverage window, `kiwami-studio/*` + `blocks/*` vs. hand-rolled boilerplate ratio, and visual-record audit status.
2. **Craft Loop Verification:** refs at minute one, self-critique of pixels against refs, actually played, style conviction, composition vs. reference, cheated look-dev, missed visual/audio defects, non-player-facing burn, and effective pivots. Mark missing evidence explicitly.
3. **Turn / Retry Burn Map (Top 3 Sinks)** · sink → transcript span & turns burned → root surface → fix with highest leverage.
4. **Four-Surface Friction Triage** · grouped by **Composable Skills**, **SDK Primitives (`kiwami-studio/*`)**, **Source-Owned Blocks (`blocks/*`)**, and **Tool Atlas (`/atlas`)**: attempted action → observed result → impact → evidence locator.
5. **Field Note Proposals (Routed by Owning Skill)** · target path under the owning composable skill (`skills/<skill>/references/*.md`, e.g. `level-design`, `gameplay-feel`, `audio`, `modeling`, `rigging-and-animation`, `materials-and-lighting`, or `make-game`), novel mechanism, evidence, and primary source. Omit unsupported promotions.
6. **What Worked** · specific skill, SDK primitive, block, or Atlas tool, with evidence and concrete benefit.
7. **Ready-to-File GitHub Issue Dump** · separate `gh issue create --title ... --body-file ...` drafts with a Markdown body for each actionable root issue (merge duplicate symptoms, rank by game impact). Include reproduction, expected vs. observed behavior, impact, evidence locator, owning surface/component, and acceptance check. Do not run `gh issue create` unless explicitly asked.

## 4. Scrub privacy before finishing

Before writing `RETRO.md` or replying, scrub the report and every issue draft of private local paths, usernames, hostnames, personal project secrets, credentials, and session/thread IDs. Use neutral placeholders such as `<project>` and transcript-relative evidence locators. Report uncertainty explicitly wherever transcript or disk evidence is missing.
