# Lighting, atmosphere, and GI

## Trigger
Surfaces are approved under neutral light and it is time to set mood, time of day, bounce, atmospheric depth, and hold the frame budget.

## Trap
Flat ambient fill to rescue dark shadows washes out form and contact. A sky disc that disagrees with the shadow direction looks impossible. Uncapped shadow-casting practicals and first-use shader compiles cause GPU spikes and hitches.

## Proven Mechanism
1. **Sun, sky & exposure (`kiwami-studio/lighting`):** `createLighting(renderer, scene)` gives a physical sky, directional sun, moon and pooled practicals. Drive time of day with `setTimeOfDay(hour)`, align with `sunDirection(azimuth, elevation)` and check `assertSkyAlignment(direction, skySun)`, and set exposure from `exposure('noon' | 'golden' | 'dusk')`.
2. **Practicals & shadows:** keep shadow-casting practicals few (`addShadowSpot`), use non-shadow `addFill` for the rest, fade practicals by sun elevation, and fit the sun shadow to the active area with `fitShadowToObject`.
3. **Bounce:** for static worlds, bake with `npx kiwami-studio bake` (directional bounce lightmaps + mesh blending). Runtime probes come from `createProbes` in `kiwami-studio/lighting`. Check AO and bounce with `?view=ao` and by moving an occluder.
4. **Stylized lighting:** for toon/graphic styles, the key light defines band placement; keep fill and ambient art-directed (often hue-shifted) rather than physical.
5. **No hitches:** `createGame` prewarms shaders at boot. Anything created later (new materials, late-loaded meshes) can still compile on first sight; create it at boot or warm it before reveal.
6. **Timing:** read `game.gpuMs` (and the `debug-hud` block) on a production build, uncontended, at native DPR.

## Proof
Lit key views beside their `refs/` frames: value grouping, focal contrast, depth and mood match the reference's intent. Play a full traversal watching for hitches and GPU spikes. Budget: `≤ 8.33 ms` at 2560×1440 and mobile DPR 3, `≤ 16.6 ms` at 3840×2160.
