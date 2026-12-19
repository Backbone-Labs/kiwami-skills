---
name: playtest
description: Use when a frame looks generic, flat, muddy, floaty or unlike refs/, when the director says "it's off", after every meaningful change, and before every STOP. Snap real player-camera frames, open them beside refs/, get a blind stranger's read, play it yourself, and fix the weakest thing.
---

# Look at it. Play it. Fix the weakest thing.

**If it isn't in the screenshot, it isn't in the build. Recall is not grounding: open the reference.**

Numbers, plans and tests can't tell you whether a frame is good; only looking can. Your eye is the test suite. Look every few minutes of active work, not once a stage.

## The loop (run it constantly, not at the end)

1. **Shot list.** Pick 4–8 named player-camera shots that carry the game (arrival, hero vista, first encounter, landmark reveal, a tight interior, the phone portrait). Pair each with the `refs/` frame it must stand next to ([art-direction](../art-direction/SKILL.md)). Add a tiny `?shot=<name>` URL handler so every shot is reproducible.
   - **Never judge from the gameplay camera alone.** For every new asset or motion, add front, side, top, an **isolated** view (HUD, arms or player hidden) and a native-resolution crop, via debug cameras, never by bending gameplay framing.
2. **Capture.** `npx kiwami-studio snap "http://127.0.0.1:5173/?shot=vista" --out shots/vista.png --phone` (needs `npx playwright install chromium`).
   - `&view=clay` (also `normals`, `ao`, `wireframe`), or `game.render.setView('clay')`, shows form without surface.
   - With ffmpeg, pair each shot with its ref: `ffmpeg -i shots/vista.png -i refs/vista.jpg -filter_complex "[0]scale=-2:720[s];[1]scale=-2:720[r];[s][r]hstack" pairs/vista.png`.
3. **Stare honestly.** Open every image at full size; never critique a file you haven't viewed. Review clay/value first, then neutral-light surfaces, then lit. If the lit frame looks good but the clay or neutral one doesn't, the lighting is hiding a defect. Write one line per image:
   `shot · region · what's wrong, in form language · which reference frame does it better · the fix`
   For example: `vista · left third · temple reads as three stacked boxes, no taper or collapse · refs/vista.jpg has a leaning, vine-broken silhouette · taper the tiers, break the NE corner, tilt the top 6°`.
   Append every generic default that slipped in to the **Defaults** list in `BRIEF.md`.
4. **Play it yourself** with real input, or ask the director to. Note where you get confused, bored or stuck, and where the camera fights you. Getting lost is design data.
5. **Find the owning layer, then fix the single weakest thing** (below), and go back to step 2. If two fixes fail to move a shot, the approach is wrong: burn that layer and rebuild it.

## Find the owner before you fix

Prove which layer causes the flaw with one switch at a time: post and fog off (is the shape real?), neutral white light (surface or lighting?), clay or unlit albedo (form or surface?), wind or animation frozen (is the shimmer motion?).

| What you see | Likely owner |
|---|---|
| Wrong in both light and shade | albedo / palette |
| Wrong only in light, or only in shade | key:fill ratio, sky, fill or probes |
| Right in clay, wrong lit | lighting is hiding or causing it |
| Everything veiled or lifted | fog, wide bloom, black lift: toggle one at a time |
| Fixing one area breaks another | a global knob was turned instead of the local cause |
| Sparkles while moving | aliasing, not art |

Before touching any global knob (exposure, fog, bloom, grade), write the cause, the one change, and what you would see if you were wrong.

## What to look for, in any style

Judge every frame against **this game's style bible** and the best example of *that* style, never against "does it look real?".

- **Silhouette & shape language:** boxy or generic masses, no primary/secondary/tertiary hierarchy, everything axis-aligned.
- **Composition:** no focal point, no landmark, no leading lines, dead negative space, wrong lens or eye height.
- **Value & depth:** muddy values (squint: do 3–5 value groups read?), no fore/mid/background layering.
- **The diagram:** symmetry, even spacing, grid alignment, identical pairs, straight banks, debris that follows the floor plan. Real places, and good stylized ones, cluster, drift and have accidents.
- **Ground & contact:** featureless ground, floating or intersecting contacts, daylight gaps, skating feet. Contact is craft in every style: a contact shadow, a dark line, a pixel.
- **Unexplained marks:** wear, stains, damage or plants with no process (gravity, water, hands, traffic, impact, growth, story).
- **Uniform treatment:** every material answering light the same way (one roughness, band ramp, palette ramp or edge weight).
- **Glow test:** every bright or glowing element must visibly light what's around it. Hide it; if nothing else in the frame changes, it's a sticker.
- **One look per frame:** mixed rendering idioms are a defect in any style: smooth gradients, smooth text or realistic foliage on a pixel or toy grid; flat vector art in a lit 3D scene; bloom or neon the bible never asked for.
- **Edges & scale:** unbuilt void past the play area, sterile repetition, scale cues that fight the style.
- **Seams & artifacts:** texture seams, shimmer at distance, outline popping, band crawl, pinholes, halos.
- **Motion & feel:** scrub a short recording frame by frame against a reference clip: timing, arcs, weight, overlap, hit-stop.

## Steer moves

Name the move instead of "make it better".

- **bolder:** amplify what this world already owns (hero shape, value split, accent), not more effects.
- **quieter:** drop contrast, saturation and motion everywhere except the focal point.
- **distill:** remove a third of the props, marks or motion in the shot.
- **ground:** contact shadow, dark line or pixel; weight into the floor; nothing floats.
- **separate:** split subject from ground by value first, then hue or edge.
- **cause:** give each mark, prop or plant the process that put it there, or delete it.

## Second opinion: blind four-up

Before a STOP, shuffle two shipped `refs/` frames with two of yours (include your hero landmark and overview shots — never cherry-pick only the safest frames). Crop every caption, filename, watermark and debug label, match aspect ratios (crop, don't pillarbox) before letterboxing to one size, and strip metadata. Hand them to fresh subagents with no code, docs, history or numbers; when available, use two reviewers on different strong-vision models. The task:

> Describe each frame as a stranger would, naming every object you see. Anything you would have to be told is the worst flaw. Does each thing read as what it is? Does the subject separate from the ground? What touches what, and what floats? Does it still read with the HUD covered, and on a phone? Rank the four, and call each one shipped, could pass, or prototype.

- Its verdict lands **before** any diagnostics, so numbers never anchor the eye. No numeric taste scores, from it or from you.
- Act first on flaws both reviewers name. Reviewing your own frames in your own context is **DEGRADED**; label it and use it only when no fresh context exists.
- Turn each finding into a `shot · region · problem · reference · fix` line, fix the worst flaw, re-snap.
- End every hand-off with one line: **worst remaining limitation and any untested path** (for example "not verified on a physical phone"), plus any requested technique you skipped. Parity is the director's call.

## Diagnostics (inform, never approve)

- `snap` prints console/WebGPU errors and `game.gpuMs`. The console must be clean. Perf is a Stage 3 budget on real hardware, not taste.
- A targeted number or scripted check may verify the correctness of a specific defect already seen on screen (did the shadow reach the dock? is the hitbox where the mesh is?). It never approves look or feel, and never replaces looking or playing. No statistical rabbit holes.

## Excuse → rebuttal

| Excuse | Rebuttal |
|---|---|
| "Tests pass and I read the source." | Tests and code can't see. Snap it and open the frame. |
| "The headless capture came out blank, so I judged from code." | A broken capture is a bug to fix (rerun headed), never an exemption from looking. |
| "gpuMs and the counts are within budget." | Numbers diagnose; they never approve. |
| "It's better than last iteration." | Compare to `refs/`, never to yourself. Git holds history. |
| "A scripted run proves it plays and looks right." | Scripts check one seen defect. Play it with real input, or hand it to the director. |
| "Bumping exposure, fog or bloom fixed it." | You moved a global knob. Find the owning layer first. |
| "The ref as a backdrop gets us the match." | That fakes the frame. Build it. |
