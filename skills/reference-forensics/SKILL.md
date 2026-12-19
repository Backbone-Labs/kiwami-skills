---
name: reference-forensics
description: Measure a disputed camera, motion, contact, silhouette, surface, sound, or lighting cue from primary reference media. Use at any stage when one specific cue is disputed and must be measured before choosing, tuning, or judging a mechanism. For building a visual target board, use art-direction instead.
---

# Reference forensics

This skill **measures one disputed cue** (a timing, a framing, a contact, a falloff). It is not how you build the reference board; that is [art-direction](../art-direction/SKILL.md) at Stage 0, and every stage keeps comparing against `refs/` through [playtest](../playtest/SKILL.md).

## Acquire primary truth

Declare the subject, shot, event, and **one observable** before pulling media. Use permitted gameplay capture, film, developer talks, or scaled original photos; never author from memory. Primary construction references (real buildings, anatomy, motion, plants, period hardware) are admitted at every stage; mood boards are a separate thing. Prefer native 60 fps footage; preserve source timestamps and flag duplicate or dropped frames.

```sh
yt-dlp -F "$url" && yt-dlp -f "$format" -o 'source.%(ext)s' "$url"
yt-dlp --skip-download --write-auto-sub --sub-langs en -o talk "$talk"
ffprobe -v error -select_streams v:0 -show_entries frame=best_effort_timestamp_time -of csv=p=0 "$clip" > times.csv
ffmpeg -i "$clip" -vf 'select=not(mod(n\,6)),scale=400:-2,tile=3x3' sheet-%03d.png
ffmpeg -i "$clip" -fps_mode passthrough frame-%06d.png
```

Use contact sheets to locate beats and native-rate frames to measure them. Cross-check transcript claims against visible frames; log cuts and gaps—frame interpolation cannot invent a missed contact.

## Reuse method, re-measure data

Never carry a fitted curve or parameter from another asset or game. Start a fresh pass per subject and write down a short measurement note: source/time range, crop or mask, units, time base, estimator, raw trace, uncertainty, missing samples, and the event that falsifies the fit.

| Domain | Pick one observable per pass, then reset |
|---|---|
| Camera & framing | Masked viewport occupancy %; vanishing points from parallel edges; focal ratios only with known scale and depth; time from first sightline to arrival (s). |
| Kinematics & motion | Track background corners via OpenCV `calcOpticalFlowPyrLK`, reject failed round trips, fit a RANSAC affine transform to subtract camera drift, then track the subject (reject parallax outliers). Use MediaPipe (21 hand / 33 body landmarks) for pose. Time anticipation, peak, overshoot, and settle in ms from onset. |
| Form & silhouette | Register orthographic profiles on shared datums; sweep a directional light strip across uniform neutral clay. |
| Surface & relief | For stylized/cel, track value-band edges across motion. When the style is PBR, decode exported tangent normals and measure tilt from `+Z` over the intended relief (a flat map where relief is intended is a defect; photos alone cannot prove relief). |
| Acoustics | Solo one stem; match analysis windows for Welch PSD and mel-spectrograms. Measure ITU BS.1770 integrated LUFS, low-band L/R correlation, spectral flatness, envelope modulation depth, or clean high-band RT60 decay above the noise floor. |
| Lighting | Invert the known transfer function at locked exposure. Sample linear luminance ratios across boundaries, penumbra width, distance falloff, shadow floor, and bounce contrast; mark tone-mapped reads as relative. |

## Contact & blind proof

Separate rigid constraints (connected joints, invariant bone lengths, zero solid interpenetration) from compliant contact; verify physical scale and material thickness before permitting compression. If measurement uncertainty exceeds the clearance, capture another angle—a single silhouette never proves contact.

Render 1:1 side-by-side plates of your build and the reference at matched framing, resolution, and timestamp (keep masks, traces, and residuals on a diagnostic copy only). Hand an independent critic randomized, unlabeled clean pairs against **external shipped work**—zero history, scores, or rationale. Log the first divergent frame and decisive cue, then fix it at the stage that owns it.

[OpenCV Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html) · [MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) · [MediaPipe Pose](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker)
