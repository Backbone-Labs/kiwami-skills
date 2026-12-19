---
name: art-direction
description: Use when a frame looks generic, default-engine, muddy or styleless, when mood words ("cinematic", "cozy", "gritty") haven't become decisions, when the look is in dispute, and at Stage 0 of every game. Builds the refs/ board, the style bible and its medium spec for any direction (photoreal, painterly, cel/toon, retro/PS1, HD-2D, graphic or arcade).
---

# Pick a direction. Pull references. Judge everything against them.

High craft means **radical conviction and visual mastery in whatever direction the game chooses**. Photorealism is one direction among many, not the bar. A Wind Waker frame is judged against the best cel work, and a PS1 corridor against the best PS1 work.

## 1. Commit to a direction (minute one)

- **If the director hasn't locked a direction, propose three first.** One paragraph each, genuinely different worlds rather than three palettes, each naming its masters; one is the bold pick you wouldn't choose first. The director picks; then commit fully.
- Name the direction and its **best-in-class exemplars**, for example:
  - photoreal ruins: Uncharted 4
  - cel: Wind Waker or Hi-Fi Rush
  - HD-2D: Octopath Traveler
  - PS1 horror: Signalis or Silent Hill
  - graphic/arcade: Journey or Sayonara Wild Hearts
- Write the **style bible** at the top of `BRIEF.md`:
  - **3–5 target frames**: the shots the slice must be able to stand next to, drawn from **at least two sources**. One reference produces a clone.
  - **5 always/never rules** covering palette and value range, edge treatment, shading model, texel or pixel density, shape language, and how light and atmosphere behave *in this style*.
  - **Medium spec**, 6–10 lines that turn every mood word into a decision read off the target frames. If a line reads like a mood, the direction isn't decided yet.
    - camera: lens/FOV and eye height
    - light: key direction and key:fill ratio
    - value: the 3–5 value groups and where contrast is spent
    - palette: roles (ground, mass, accent, light, shadow), not a swatch list
    - edges and surface: edge weight, band count or roughness spread
    - atmosphere: fog density, colour and falloff
    - form: silhouette and scale cues; what the medium may carry and how it moves

    A PS1 spec might read "affine warp, 320×240 dither, vertex snap"; a photoreal one "35 mm, 1:4 key:fill, AgX".
  - **Named deviations:** one line per deliberate departure from real light, form or motion, with its boundary, for example "vertex snap, world geometry only, not the HUD" or "3 cel bands, violet shadows, no specular". Anything off-real that isn't on this list is a bug.
  - **Defaults** this project keeps slipping into, a list that grows after every critique ([playtest](../playtest/SKILL.md)). Seed it with engine defaults: the stock HDRI studio look, one roughness or band ramp everywhere, grey-blue distance fog, unmotivated bloom or emissive, everything centred and axis-aligned, flat ambient fill, a dark void past the play area, corner-bracket or web-app HUD chrome (pill buttons, system fonts, settings rows). The brief can earn any item back.

## 2. Build `refs/` before building anything

Collect 15–40 frames in `refs/`, each with a one-line lesson saying what to steal: composition, scale, shape language, value, light, or how the player is guided. Include 3–6 **masters**, the shipped works that define peak craft in this direction. **Primary construction references** (real buildings and surveys, anatomy, motion, plants, period hardware limits) are admitted at every stage, because they teach how things are built. Mood boards are not: a vibe without a lesson teaches nothing. Use real sources that match the direction:

- **Shipped games:** timestamped frame grabs from longplays, for example `yt-dlp -f "bv*[height<=1080]" -o ref.mp4 <url>` then `ffmpeg -ss 00:12:34 -i ref.mp4 -frames:v 1 refs/u4-ch11-1234.png`.
- **Art books and concept breakdowns** (ArtStation, *The Art of …*).
- **Animation model sheets and color keys** for stylized work.
- **Real-location photography** (Wikimedia Commons, Flickr CC) when the direction is grounded. **GDC level-design talks** for spatial intent.
- Keep frames 1:1 and never crop them to taste. Open a reference before judging against it; recall is not grounding.
- Make a one-screen contact sheet: `ffmpeg -pattern_type glob -i 'refs/*.png' -vf "scale=480:-2,tile=6x5" -frames:v 1 refs/_sheet.png`.

## 3. Read a reference like an artist (any style)

- **Composition:** focal point, framing, leading lines, where the eye lands first.
- **Shape language:** primary/secondary/tertiary forms, silhouette, what's round, sharp, leaning or broken.
- **Value structure:** squint for 3–5 value groups, and find where the contrast is spent.
- **Depth:** foreground, midground and background layering, and atmosphere.
- **Rhythm and scale:** repetition versus variation, and scale cues (real or deliberately caricatured).
- **Light:** read sun direction and elevation from two or three cast shadows; if they disagree, the ref is a composite. Note which faces are lit and where speculars sit.
- **Lens:** read eye height from the horizon (people at different depths share it). Match camera and scale before judging any surface: a mismatch that grows with depth is lens/FOV, a constant offset is framing. Move the camera; never bend the world to fit one frame.
- **Guidance:** how the player is led (light, landmarks, color, affordances).
- **Refusals:** what this style never does. That restraint is part of the craft.
- **Causes:** what process put each mark, plant, stain or prop there, and whose ordinary day the space serves. Good stylized work has causes too; they may be narrative or compositional.

## 4. Use it every stage

- **Stage 1–2 (blocking):** grey clay (`?view=clay`) for 3D form. For graphic, flat, cel and HD-2D directions, where color shapes *are* the form, flat unlit value/color-key blocks from the bible's palette are allowed. Neither allows textures or final light. Hold this stage until the clay shots stand up next to the target frames.
- **Stage 3 (surface and light):** surfaces and light must obey the bible's rules. Bloom, neon emissives and wet floors come in only if the bible asks for them.
- **Built to the frame edge, native HUD:** everything the camera sees is built, and the HUD uses the game's own type, edges and texture ([level-design](../level-design/SKILL.md), [ui-and-hud](../ui-and-hud/SKILL.md)).
- **Provenance:** tag each key decision (target frame, medium-spec line, hero prop or kit) `ref` (from a named `refs/` frame), `inferred` (one view or typical real size) or `invented` (in no ref). Untagged counts as invented; list the invented ones at every STOP.
- **Every critique** asks one question: *does this frame obey our style bible as well as the best example of this style does?* Run the critique with [playtest](../playtest/SKILL.md).
- **Thumbnails and paint-overs** of your own clay frames are fine for exploring composition. Never paste them, or any reference, into the game as a backdrop, skybox or billboard.
