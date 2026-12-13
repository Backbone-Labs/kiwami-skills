---
name: parallel-poc-research
description: Spike and score competing game production techniques in parallel when the winning mechanism is uncertain. Use for isolated prototypes with a frozen benchmark, kill/keep criteria, serialized GPU timing, and blind review.
---

# Parallel proof of concept

## Freeze the hypothesis & benchmark

State one observable player outcome and one failure mode likely to break it. If a single primary measurement resolves the question, run [reference-forensics](../reference-forensics/SKILL.md) first.

Freeze one **read-only benchmark** before spawning spikes. Record hashes for inputs, external shipped reference, seed, timed action trace, camera, capture settings, device tier, harness, and output schema—plus a **withheld validation case** unseen during prototyping. Pre-register the kill/keep rubric: metric, units, hard rejection threshold, blind review question, and tie-break rule. A faster mechanism that misses the player outcome fails both intent and benchmark.

## Run 2–3 orthogonal spikes in parallel

- Assign each isolated directory a genuinely distinct mechanism behind the same interface and equal time budget (e.g., baked field vs. analytic model vs. runtime simulation—never three parameter sweeps of one approach).
- Share only the frozen read-only inputs. Isolate dependencies, caches, build outputs, and logs. Never let one spike inspect another's output or modify the main game repo.
- Each spike must return a reproducible run command, verified input hash, raw metric trace, clean capture, resource cost, and its first observed failure. Reject mutated inputs; if the fixture itself is flawed, freeze a new version and rerun every candidate.

## Kill / keep verdict before integration

1. Replay all candidates in the same harness. Interleave run order, **serialize GPU timings** on the same idle physical device, and report median, nearest-rank p95, and spread. Separate cold start from steady state.
2. Auto-kill any hard-constraint failure (errors, budget breach, invariant violation). Blind-review randomized, matched pairs of survivors against **external shipped work**—withhold method names, costs, scores, and prior drafts.
3. Unblind only after verdicts are recorded, then run the withheld case on top candidates. If zero candidates pass both quantitative and blind gates, kill the batch and change the starting hypothesis. If uncertainty spans the tie-break, collect another trial.
4. Port **only the single proven winner** behind the existing production interface. Rerun both the frozen and withheld cases inside the game and reject integration drift. Commit the decision receipt and regression test, delete temporary spike directories, keep Git for history, and return to the active gate's turn-stop.
