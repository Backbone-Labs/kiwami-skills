# Stylized and NPR look-dev

## Trigger
A cel-shaded, toon, flat-shaded, painterly, or graphic-novel game looks muddy, loses 3D form clarity in motion, shimmers on thin outlines, or suffers ugly terminator artifacts on faces and organic forms.

## Trap
Forcing stylized assets through a PBR micro-normal noise gate (`p95_tilt_deg >= 8°`) injects gritty photographic specular noise that destroys clean graphic shapes. Conversely, relying on unlit flat colors or uncalibrated post-process outlines breaks depth readability, produces flickering 1-px lines, and collapses silhouettes against backgrounds.

## Proven Mechanism
1. **Controlled shading normals (not micro-noise):** Keep surface normals intentionally simplified so light terminators read as crisp graphic shapes. For stylized characters and faces, transfer smoothed or proxy-sphere normals onto facial geometry (custom vertex normals) to eliminate harsh nose/cheek self-shadowing while keeping crisp bevel/crease normals on hard props.
2. **Band & terminator control in TSL:** Author lighting response in `three/tsl` on `NodeMaterial` (`assertAllNodeMaterials`) using smoothstepped or ramp-lookup `N · L` bands with anti-aliased transition widths (`fwidth(ndotl)`) so cel steps never alias or crawl during camera motion. Keep band thresholds tied to art-directed value hierarchy (light, midtone, core shadow, bounce).
3. **Shadow hue-shifting & value grouping:** Never shade shadows by multiplying albedo by neutral gray. Shift shadow regions toward a deliberate cool or warm hue and lower chroma relative to the lit side, reserving highest contrast and saturation for gameplay-critical silhouettes and interactive focal points.
4. **Painterly & brushstroke restraint:** When combining painted projections or brushstroke breakup with stylized lighting, keep base normals bound to clean form geometry and cap any high-pass brushstroke micro-relief to subtle matte roughness variation rather than noisy normal perturbations.
5. **Stable rim & outline discipline:** Author distance-compensated outlines (inverted-hull extrusion with smoothed outline normals, or depth/normal-discontinuity edge detection weighted by screen-space derivatives) and Fresnel rim bands anchored to key-light direction so silhouettes stay crisp across `1×`–`3×` DPR without swimming.

## Hard Proof Gate
- **Neutral white-light band sweep (Gate 3):** Sweep a calibrated neutral white key light `360°` around the hero asset and animate core poses/camera orbits at native DPR. Verify terminator bands glide smoothly with zero jagged self-shadow pops on faces, zero 1-px outline shimmer, and zero unintended PBR micro-noise.
- **Value-readability check:** Convert gameplay-distance frames to luminance-only grayscale; confirm foreground interactive silhouettes separate cleanly from midground and background value bands without relying on mood lighting or bloom.
- **No PBR-gate misfire:** Explicitly record the style-specific proof (band stability, custom normal plates, grayscale value check) instead of running a PBR normal-tilt floor.

## Evidence
Art-directed normal simplification (custom/proxy face normals, derivative-aware TSL cel ramps, and hue-shifted shadows) preserves graphic readability across lighting angles and camera motion, whereas photographic micro-normal injection degrades cel band stability and causes specular aliasing at gameplay distance.
