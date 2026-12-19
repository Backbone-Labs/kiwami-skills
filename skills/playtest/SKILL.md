---
name: playtest
description: Use when a frame looks generic, flat, muddy, floaty or unlike refs/, when the director says "it's off", after every meaningful change, and before every STOP. Snap real player-camera frames, open them beside refs/, get a blind stranger's read, play it yourself, and fix the weakest thing.
---

# Look at it. Play it. Fix the weakest thing.

**If it isn't in the screenshot, it isn't in the build. Recall is not grounding: open the reference.**

Numbers, plans, tests and overheads cannot tell you whether a frame is good. Only looking can. This loop is the only way work passes in Kiwami. Your eye is the test suite. Look every few minutes of active work, not once a stage.

## The loop (run it constantly, not at the end)

1. **Shot list.** Pick 4–8 named player-camera shots that carry the game, for example arrival, hero vista, first encounter, landmark reveal, a tight interior, and the phone portrait. Pair each with the `refs/` frame it must stand next to (see [art-direction](../art-direction/SKILL.md)). Give your game a tiny `?shot=<name>` URL handler that places the camera, so every shot can be reproduced from a URL.
   - **Never judge from the gameplay camera alone.** For every new asset or motion, add inspection shots: front, side and top; an **isolated** view (hide the HUD, arms, weapon or player); and a close crop at native resolution. Build debug cameras and isolation toggles for this. Never bend the gameplay framing to show an asset off.
2. **Capture.** Use `npx kiwami-studio snap "http://127.0.0.1:5173/?shot=vista" --out shots/vista.png --phone`. Snap needs Playwright Chromium (`npx playwright install chromium`).
   - Add `&view=clay` (also `normals`, `ao`, `wireframe`) to see form without surface. `game.render.setView('clay')` does the same from code.
   - If ffmpeg is installed, lay each shot beside its reference for a pair: `ffmpeg -i shots/vista.png -i refs/vista.jpg -filter_complex "[0]scale=-2:720[s];[1]scale=-2:720[r];[s][r]hstack" pairs/vista.png`.
3. **Stare honestly.** Open every image at full size. Actually load it; never critique a file you haven't viewed. Review in order: clay/value first, then neutral-light surfaces, then lit. If the lit frame looks good but the clay or neutral one doesn't, the lighting is hiding a defect. For each image, write one line in exactly this form:
   `shot · region · what's wrong, in form language · which reference frame does it better · the fix`
   For example: `vista · left third · temple reads as three stacked boxes, no taper or collapse · refs/vista.jpg has a leaning, vine-broken silhouette · taper the tiers, break the NE corner, tilt the top 6°`.
   Then name every generic default that slipped in anyway and append it to the **Defaults** list in `BRIEF.md` ([art-direction](../art-direction/SKILL.md)).
4. **Play it yourself.** Run the dev build and move through the route with real input, or ask the director to play. Notice where you get confused, bored or stuck, and where the camera fights you. A person getting lost is design data.
5. **Fix the single weakest thing,** then go back to step 2. If two fixes fail to move a shot, the approach is wrong: burn that layer and rebuild it.

## What to look for, in any style

Judge every frame against **this game's style bible**, never against "does it look real?". A cel, PS1, HD-2D or graphic frame is judged against the best example of *that* style.

- **Silhouette & shape language:** boxy or generic masses, no primary/secondary/tertiary hierarchy, everything axis-aligned.
- **Composition:** no focal point, no landmark, no leading lines, dead negative space, wrong lens or eye height.
- **Value & depth:** muddy values (squint: do 3–5 value groups read?), no fore/mid/background layering.
- **The diagram:** symmetry, even spacing, grid alignment, pairs of identical things, straight banks, debris that follows the floor plan. Real places, and good stylized ones, cluster, drift and have accidents.
- **Ground & contact:** flat featureless ground, floating or intersecting contacts, daylight gaps, skating feet. Contact is craft in every style: a contact shadow, a dark line, a pixel.
- **Unexplained marks:** wear, stains, damage, plants or decoration with no process behind them (gravity, water, hands, traffic, impact, growth, story). One consequential event beats a thousand scratches.
- **Uniform treatment:** every material answering light the same way (one roughness, one band ramp, one palette ramp, one edge weight). It must still differ under neutral light.
- **Rhythm & scale:** sterile repetition, scale cues that fight the style (real or deliberately caricatured), dead edges where the world ends abruptly.
- **Seams & artifacts:** texture seams, shimmer at distance, outline popping, band crawl, pinholes, halos.
- **Style fidelity:** anything that breaks the bible, such as a realistic texture in a cel world, smooth shading in a PS1 world, or bloom or neon the bible never asked for.
- **Motion & feel:** for motion questions, capture a short screen recording, scrub it frame by frame (game, front, side and top views), and compare it against a reference clip. Check timing, arcs, weight and overlap, and look at the frame the player actually sees, including hit-stop freezes.

## Steer moves

Name the move instead of "make it better". Director and agent share these words; each is one concrete move in any style.

- **bolder:** amplify what this world already owns (its hero shape, value split, accent). More effects is not bolder.
- **quieter:** drop contrast, saturation and motion everywhere except the focal point.
- **distill:** remove a third of the props, marks or motion in the shot.
- **ground:** fix contact. Contact shadow, dark line or pixel; weight into the floor; nothing floats.
- **separate:** split subject from ground by value first, then hue or edge.
- **cause:** give each mark, prop or plant the process that put it there, or delete it.

## Second opinion: a stranger describes the frame

Before a STOP, run a **blind four-up**. Shuffle two shipped `refs/` frames with two of yours, letterbox them to one size, and strip filenames and metadata. Hand them to a fresh subagent, ideally a different strong-vision model, with no code, docs, history or numbers, and this task:

> Describe each frame as a stranger would, naming every object you see. Anything you would have to be told is the worst flaw. Then: does each thing read as what it is? Does the subject separate from the ground? What touches what, and what floats? Does it still read with the HUD covered, and on a phone? Do not score.

- Its verdict lands **before** any diagnostics, so numbers never anchor the eye.
- No taste scores, from it or from you: a score finds nothing to fix.
- Reviewing your own frames in your own context is **DEGRADED**. Label it that way, and use it only when no fresh context exists.
- Turn each finding into a `shot · region · problem · reference · fix` line. Fix the worst flaw in your frames first, then re-snap.

## Diagnostics (inform, never approve)

- `snap` prints console/WebGPU errors and `game.gpuMs`. The console must be clean.
- Perf is a budget checked on real hardware at Stage 3 (see the repo targets). It is not taste.
- Numbers only *confirm* a defect you already saw in a frame, for example measuring highlight brightness per region after noticing "everything reads the same". Every investigation must target a defect visible in a frame; no statistical rabbit holes.
- Freezing animation for clean comparison shots is fine. Building infrastructure for it is not the work.

## Excuse → rebuttal

| Excuse | Rebuttal |
|---|---|
| "Unit tests and type checks pass." | Tests can't see. Snap it and open the frame. |
| "I read the source; the geometry is right." | Code isn't the frame. If it isn't in the screenshot, it isn't in the build. |
| "The headless capture came out blank, so I judged from code." | A broken capture is a bug to fix (rerun headed), never an exemption from looking. |
| "gpuMs and the counts are within budget." | Numbers diagnose; they never approve. |
| "Here's everything that landed." | An inventory isn't a judgment. Say how each shot looks beside its reference. |
| "I know what the reference looks like." | Recall is not grounding. Open the reference. |
| "It's better than last iteration." | Compare to `refs/`, never to yourself. Git holds history. |
| "A scripted run or stat will prove it plays." | Play it with real input, or hand it to the director. Getting lost is design data. |
| "The ref as a backdrop gets us the match." | That fakes the frame. Build it. |
| "It matches the references." | Parity is the director's call. Say what your evidence can't prove ("not verified on a physical phone") and disclose any requested technique you skipped. |
