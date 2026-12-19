---
name: parallel-poc-research
description: Use when two or three plausible techniques could produce the look or feel and the winner is unclear. Spikes genuinely different approaches in parallel, compares them visually against references (or by timing when the question is perf), and ports one winner. Works at any stage.
---

# Parallel proof of concept

Use this rarely: only when two or more plausible mechanisms exist and picking wrong would cost a day. If one primary measurement settles the question, run [reference-forensics](../reference-forensics/SKILL.md) instead.

## Frame the question

State the player-visible outcome you want and the failure most likely to break it. Fix what every spike shares: the same scene or fixture, the same camera shots, the same `refs/` frames to compare against, and (for perf questions) the same device.

## Run 2–3 orthogonal spikes

- Each spike gets a genuinely distinct mechanism behind the same interface and an equal time budget (e.g. baked vs. analytic vs. runtime simulation; never three parameter sweeps of one idea).
- Isolate them (separate directories or worktrees); never let one spike edit the main game or read another's output.
- Each returns a run command, snaps at the shared shots, its cost, and the first failure it hit.

## Pick a winner

1. Put the spikes' snaps side by side with the reference frames. Name the weakest thing in each (shot · region · problem · reference). A [playtest](../playtest/SKILL.md) blind critic that sees images only, ideally a different strong-vision model, is a good tie-breaker.
2. If the question is performance, time each spike on the same idle device in a production build and compare median and worst frames; separate cold start from steady state.
3. Kill anything that breaks the budget or the look. If none pass, change the hypothesis, not the bar.
4. Port **only the winner** behind the production interface, check it in the real game with the same shots, and delete the spike directories. Git keeps history.
