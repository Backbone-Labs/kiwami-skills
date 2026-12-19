# Six-view projection

## Trigger
A multi-view painted or photogrammetric asset looks detailed head-on, yet a moving neutral white light slides across a flat surface, seams tear, or painted shadows stick to geometry.

## Trap
Projecting raw painted views directly onto UVs bakes directional shading, specular glints, and background bleed into albedo while leaving normals flat (`#8080FF`). Differentiating raw RGB luminance into height turns painted stripes and decals into fake physical ridges. Unfiltered hallucinated views introduce ghosting across overlapping cameras.

## Proven Mechanism
1. **Freeze geometry & calibrated cameras:** Lock the triangulated mesh, transforms, non-overlapping UVs (`≥ 75%` utilization, mip-safe gutters), and tangent basis. Render orthographic `±X, ±Y, ±Z` (or calibrated multi-camera) depth, face normals, part IDs, and foreground masks at identical scale. Projection tools are listed in [Atlas](https://kiwami-studio.pages.dev/atlas); verify that a tool installs and runs before building on it.
2. **Visibility, grazing & drift gating:** Reconstruct 3D position per occupied UV texel and project into each camera. Reject backfaces, part-ID mismatches, grazing angles (`n · v <= 0.18`), and depth-occluded samples via exact first-hit depth or BVH visibility. Quarantine views whose painted silhouette fails foreground IoU against ground-truth masks, and attenuate near-silhouette pixels to prevent background bleed before weighted blending (`w = V · max(0, n · v)^p · m_edge`). Mark unseen cavities explicitly before gutter dilation.
3. **De-lit (delighted) albedo:** Strip broad illumination gradients, specular highlights, cast shadows, and baked contact darkening from projected color so albedo carries only intrinsic reflectance. Keep pigment/stripe masks separate from physical relief masks.
4. **Multi-wavelength tangent-normal extraction:** Build physical height in metric units by separating macro seams, medium grain, and fine wear at their true texel pitch. Differentiate `(-dh/dx, -dh/dy, 1)` strictly inside chart interiors (never across UV seams). Rotate projected normal detail into a common surface frame, transform into the exported tangent basis (respecting mirrored handedness), combine micro-detail via Reoriented Normal Mapping (RNM), and renormalize.
5. **Linear packing & neutral sweep:** Bind albedo as sRGB and normal/ORM (`R=AO, G=Roughness, B=Metalness`) as linear data. Sweep a single neutral white light at fixed exposure with colored lights, fog, and bloom disabled.

## Diagnostics (inform, never approve)
- Coverage: atlas utilization, uncovered texels before dilation, and cross-view colour disagreement; quarantine views with bad silhouettes rather than averaging them in.
- When the style is PBR: decode mip-0 tangent normals on each relief mask; a flat `#8080FF` result on a surface meant to have relief is a defect.

## Proof
Two raking white-light angles on full albedo and on a neutral-grey override, beside the reference: highlights travel smoothly across seams and relief.

## Evidence
Calibrated masked photo blending (Callieri et al. 2008; Waechter et al. 2014) plus silhouette-IoU view gating eliminates background bleed and cross-view ghosting; pairing raw albedo, UV, normal, and ORM atlases with uniform-gray raking-light macros catches missing relief hidden behind color noise.
