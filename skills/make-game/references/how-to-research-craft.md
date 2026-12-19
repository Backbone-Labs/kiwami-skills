# Hunt the decision behind a reference

## Trigger
The team can name adjectives or moods, but cannot predict what the player will perceive, decide, or miss.

## Trap
Highlight reels cut the lead-in and recovery. Conference transcripts omit where the speaker points on screen. Static screenshots hide pacing, occlusion, and input-to-response timing.

## Proven Mechanism
Before inventing a custom tool or procedural generator, fetch `https://kiwami-studio.pages.dev/llms.txt` or `https://kiwami-studio.pages.dev/atlas.json` and check existing tools for the active stage. Then consult only the row matching your current stage:

| Stage | Primary source to hunt | Extract |
|---|---|---|
| 0 | [GDC Vault](https://gdcvault.com/) and developer postmortems (`"[genre] [mechanic] postmortem"`); art books and concept breakdowns for the chosen style | One core trade-off, its rejected alternative, a timestamped play sequence proving the payoff, and the style's always/never rules |
| 1 | Graybox walkthroughs and blockout-to-final comparisons | Study blockout **and** final side by side; what changed between them is the lesson. Time the first sightline, commitment point, input window and recovery |
| 2 | Reference matching the style: real-world photo sets and [Polycount](https://polycount.com/) construction breakdowns for grounded work; model sheets, turnarounds and concept art for stylized work | Proportions, load-bearing joints, negative space, shape language and scale cues |
| 3 | [80 Level](https://80.lv/) breakdowns (PBR channel splits, or stylized color keys and shading ramps) and [Advances in Real-Time Rendering](https://advances.realtimerendering.com/) slides | Value hierarchy in motion, how this style treats surface and light, render-pass order, and measured GPU cost on named hardware |

### Ground every claim in primary media

1. Trace secondary summaries back to the original talk, paper, or credited studio. Record the exact URL, timestamp or slide number, what is directly observable, and what remains an inference.
2. For permitted video, align auto-captions to a frame contact sheet around the decisive beat so spoken rationale matches the visible state:

```sh
yt-dlp --skip-download --write-auto-sub --sub-langs "en.*" --sub-format vtt "$URL"
ffmpeg -ss 00:01:12 -i study.mp4 -vf "fps=2,scale=480:-2,tile=3x3" -frames:v 1 beats.png
```

3. Step through native-rate frames around any transition; contact sheets locate beats, full frames measure them.
4. For motion or rig studies, film original reference or use licensed footage. Measure joint timing and phase order without extracting third-party game assets.
5. When a cue is disputed across sources, escalate to [reference-forensics](../../reference-forensics/SKILL.md). When two mechanisms remain viable, spike both via [parallel-poc-research](../../parallel-poc-research/SKILL.md).

## Check
Pair one primary authored explanation with a continuous observed sequence or measurement, then convert it into a falsifiable prediction for the current stage. If a clip omits the lead-in or recovery, discard it and acquire an uncut take before locking metrics or tuning parameters.

## Evidence
A destination frame can match a reference still while gameplay fails because the cue arrived too late to act on. Measuring first-sight timestamp minus last-reversible-input timestamp exposes the defect immediately: a negative margin proves the layout or feedback failed regardless of how good the still looks.
