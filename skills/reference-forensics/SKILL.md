---
name: reference-forensics
description: Measure a disputed camera, motion, contact, silhouette, surface, sound, or lighting cue from primary reference media. Use at any gate before choosing, tuning, or judging a mechanism.
---

# Reference forensics

## Acquire primary truth

Declare the subject, shot, event, and **one observable** before pulling media. Use permitted gameplay capture, film, developer talks, or scaled original photos—never author from memory. Prefer native 60 fps footage; preserve source timestamps and flag duplicate or dropped frames.

```sh
yt-dlp -F "$url" && yt-dlp -f "$format" -o 'source.%(ext)s' "$url"
yt-dlp --skip-download --write-auto-sub --sub-langs en -o talk "$talk"
ffprobe -v error -select_streams v:0 -show_entries frame=best_effort_timestamp_time -of csv=p=0 "$clip" > times.csv
ffmpeg -i "$clip" -vf 'select=not(mod(n\,6)),scale=400:-2,tile=3x3' sheet-%03d.png
ffmpeg -i "$clip" -fps_mode passthrough frame-%06d.png
```

Use contact sheets to locate beats and native-rate frames to measure them. Cross-check transcript claims against visible frames; log cuts and gaps—frame interpolation cannot invent a missed contact.

## Reuse method, re-measure data

Never carry a fitted curve or parameter from another asset or game. Start a fresh pass per subject and emit one **measurement receipt**: source/time range, crop or mask, units, time base, estimator, raw trace, uncertainty, missing samples, and the event that falsifies the fit.

| Domain | Pick one observable per pass, then reset |
|---|---|
| Camera & framing | Masked viewport occupancy %; vanishing points from parallel edges; focal ratios only with known scale and depth; time from first sightline to arrival (s). |
| Kinematics & motion | Track background corners via OpenCV `calcOpticalFlowPyrLK`, reject failed round trips, fit a RANSAC affine transform to subtract camera drift, then track the subject (reject parallax outliers). Use MediaPipe (21 hand / 33 body landmarks) for pose. Time anticipation, peak, overshoot, and settle in ms from onset. |
| Form & silhouette | Register orthographic profiles on shared datums; sweep a directional light strip across uniform neutral clay. |
| Surface & relief | For stylized/cel, track value-band edges across motion. For PBR relief, decode exported tangent normals, normalize, and measure tilt from `+Z` (require `p95 ≥ 8°` where relief is intended; photos alone cannot prove this). |
| Acoustics | Solo one stem; match analysis windows for Welch PSD and mel-spectrograms. Measure ITU BS.1770 integrated LUFS, low-band L/R correlation, spectral flatness, envelope modulation depth, or clean high-band RT60 decay above the noise floor. |
| Lighting | Invert the known transfer function at locked exposure. Sample linear luminance ratios across boundaries, penumbra width, distance falloff, shadow floor, and bounce contrast; mark tone-mapped reads as relative. |

## Contact & blind proof

Separate rigid constraints (connected joints, invariant bone lengths, zero solid interpenetration) from compliant contact; verify physical scale and material thickness before permitting compression. If measurement uncertainty exceeds the clearance, capture another angle—a single silhouette never proves contact.

Replay held-out beats and render 1:1 side-by-side plates at matched framing, resolution, and timestamp (keep masks, traces, and residuals on a diagnostic copy only). Hand an independent critic randomized, unlabeled clean pairs against **external shipped work**—zero history, scores, or rationale. Log the first divergent frame and decisive cue, then reopen the owning gate.

[OpenCV Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html) · [MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) · [MediaPipe Pose](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker)
