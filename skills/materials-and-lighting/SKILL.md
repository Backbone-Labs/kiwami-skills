---
name: materials-and-lighting
description: Use when surfaces all answer light the same way, values go muddy, tiling shows, the frame has the stock HDRI look, light hides form defects, or GPU time is over budget. Authors surfaces under neutral light, then lighting, atmosphere, GI and perf at Stage 3, in any direction (photoreal, painterly, toon, retro, graphic).
---

# Materials and lighting (Stage 3: Surface, light & perf)

Two passes, in order: **surface truth under neutral light**, then **mood and staging**. Never let mood light, fog or bloom hide broken values, seams or shader noise. Works for every style; the style bible (`refs/` + always/never rules, see [art-direction](../art-direction/SKILL.md)) decides what "right" looks like.

## 1. Surfaces under neutral light

- **Review the neutral sheet before any lit frame.** If the lit frame looks good but the neutral sheet doesn't, the lighting is hiding a defect.
- Lock form, UVs and camera from Stage 2. Light with neutral white only (no coloured key/fill, fog, bloom or exposure tricks).
- Match each surface against its `refs/` frames: value range, roughness or band response, wear, seams, tiling scale. Send any silhouette problem back to clay.
- **Style decides the method:**
  - *PBR:* scanned or synthesized tileables (Poly Haven, Fab/Quixel, owned packs via `assets` where installed), linear ORM packing, real tangent relief.
  - *Toon / cel / flat / painterly / retro:* value bands, hue-shifted shadows, clean or custom normals, stable outlines, palette and texel-density rules from the style bible. Never force PBR micro-normal noise onto a graphic style.
- **Every material class answers light differently** (roughness/spec for PBR, band count and terminator for cel, edge treatment for painterly, palette ramp for retro), and the difference survives the neutral sheet.
- **Every mark has a cause:** gravity, water, hands, traffic, impact, growth. Drive wear from one shared field so systems agree; one consequential event beats a thousand scratches.

## 2. Lighting, atmosphere, GI

- `kiwami-studio/lighting`: `createLighting(renderer, scene)` returns sun/sky/moon plus `setTimeOfDay(hour)`, `exposure('noon' | 'golden' | 'dusk')`, `addFill`, `addShadowSpot`, `fitShadowToObject`. Align sky and shadow with `sunDirection(azimuth, elevation)` + `assertSkyAlignment`.
- **Baked bounce:** `npx kiwami-studio bake --input <scene.json|model.glb> [--samples --bounces --sun az,el]` bakes directional bounce lightmaps plus mesh blending offline. Use it for static worlds before reaching for heavier runtime GI.
- Light like a cinematographer: light provenance, key/fill/rim ratio, value grouping, focal contrast, depth. **Quality ≠ bloom, neon emissives or wet floors**; use them only when the style bible asks for them.
- **Glow test:** every bright or glowing element (lamp, screen, fire, emissive trim, VFX) must visibly light what's around it: spill on the wall, the ground, the character. Hide it; if nothing else in the frame changes, it's a sticker. Give it a real light, bounce or bake, or dim it.
- No placeholder VFX primitives (sphere/dodecahedron debris, blurry noise blobs); use authored or captured flipbooks that match the style.

## 3. Diagnostics (inform, never approve)

- Named render views: `?view=beauty|clay|wireframe|normals|ao`, or `game.render.setView(...)` from code.
- `createGame` prewarms shaders at boot; watch for hitches while playing.
- `game.gpuMs` and the `debug-hud` block for frame cost. Budget: `≤ 8.33 ms` GPU at 1440p and mobile DPR 3, `≤ 16.6 ms` at 4K; time a production build on real hardware. See [WebGPU traps](../make-game/references/threejs-webgpu-and-streaming-traps.md).
- Colour space: `bindTexture(tex, 'color')` for albedo (sRGB), `bindTexture(tex, 'data')` for normal/ORM. `assertAllNodeMaterials(scene)` from `kiwami-studio/game` catches classic materials on the WebGPU path.

## 4. Proof: look and play

Run the [playtest](../playtest/SKILL.md) loop: snap beauty, clay and a phone-portrait frame from the key views, put them beside the `refs/` frames, name the weakest thing per frame (shot · region · problem · reference · fix), fix it, repeat. Sweep a light across hero surfaces to check that relief and bands move correctly. Play the build to catch shimmer, popping and hitches that stills hide.

## 5. On-demand references (one hop)

| Trigger | Read |
|---|---|
| Physically based surfaces, baking, ORM packing, anti-tiling | [PBR authoring and baking](references/pbr-authoring-and-baking.md) |
| Painted or photographed multi-view projection, de-lighting | [Six-view projection](references/six-view-projection.md) |
| Cel, toon, flat, painterly, graphic, retro | [Stylized and NPR look-dev](references/stylized-and-npr-lookdev.md) |
| Sun/sky, exposure, practical fills, AO/GI, fog, GPU timing | [Lighting, atmosphere, and GI](references/lighting-atmosphere-and-gi.md) |
