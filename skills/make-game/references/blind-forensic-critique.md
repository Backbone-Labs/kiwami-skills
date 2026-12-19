# Blind forensic critique and GPU sign-off

## Trigger
A curated hero still earns praise, yet players miss cues in motion or frame budgets only hold when the profiler is closed.

## Trap
Identifying filenames bias reviewers toward forgiving known defects. CPU queue-submission time can look fast while the GPU misses frames. Mean frame times conceal traversal and shader-compile spikes.

## Proven Mechanism
1. Pair the production build against external shipped SOTA frames at matched gameplay distance, action phase, and aspect ratio. Capture ordinary traversal, peak scene complexity, and failure/recovery from an uncut deterministic input run.
2. At locked cameras (using the single deterministic clock `t` to freeze identical action phases), capture native desktop beauty, a narrow portrait phone viewport, and diagnostic plates (clay, normal, wireframe as relevant). Cut four 1:1 zoomed crops covering contact, material seam, silhouette, and distant readability. Keep full frames; strip metadata, captions, and identifying filenames.
3. Hand randomized, clean pairs to a fresh independent reviewer with only the images, player task, and neutral rubric. Run an explicit **Slop-Tell Hunt** matched to the chosen art direction (weak silhouettes, muddied values, floating contacts, sterile repeats, wrong eye-height or lens distortion, placeholder sphere/Perlin-blob VFX, plus uniform roughness or razor-sharp 90° edges for PBR) and prioritize **camera framing & focal-length fixes before tweaking shaders**. Withhold code, timings, author rationale, prior verdicts, and fix history.
4. Require every finding to specify frame, pixel region, observed delta, player consequence, and severity. Map each defect to its earliest owning gate, fix at the root, and repeat blind review between polish passes. Never add legacy comparison toggles or score against prior drafts.
5. Benchmark production separately on an idle physical GPU. Record adapter, browser, drawing-buffer dimensions, MSAA sample count, and timestamp-query support. Enable `trackTimestamp`, warm up, and replay the same route across multiple runs.
6. Read GPU spans with `resolveTimestampsAsync('render')` (plus compute queries where used). Bind resolved samples to frame IDs covering the full frame without double-counting overlapping spans. Reject missing, stale, or zero query results; never substitute `performance.now()` for GPU time. Log wall-frame pacing separately.

## Hard Proof Gate
Report sample count, median, and nearest-rank p95 per device and run. Require WebGPU, native DPR, and 4× MSAA with GPU p95 **≤ 8.33 ms** at 2560×1440 and mobile DPR 3 (1170×2532 or landscape), and **≤ 16.6 ms** at 3840×2160. Missing hardware or timestamps means unverified. Require zero console, CSP, page, and WebGPU errors, zero playable shader-compile hitches, and zero open Critical or Major defects. Drain queued work, collect late errors, and in a `finally` block dispose resources, stop servers, close isolated browsers, and clean temporary staging while retaining anonymized plates and raw timing logs.

## Evidence
Re-verify timestamp queries against the pinned renderer backend after a viewport resize and a second full traversal. Monotonically growing GPU resource counts or dropped timestamp samples invalidate the pass even if reported p95 drops.
