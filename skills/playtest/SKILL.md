---
name: playtest
description: Verify your own game work the way a studio lead does: render real frames from the player camera, play it yourself, and compare honestly against the refs/ board. Use after every meaningful change, at every stage, and before every STOP.
---

# Look at it. Play it. Fix the weakest thing.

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

## Second opinion

Before a STOP, run a **blind four-up**. Shuffle two shipped frames from `refs/` with two of yours, then letterbox them to the same size and strip filenames and metadata. Hand them to a fresh subagent, ideally a different strong-vision model, with one task: *"Rank these by most damaging flaw and cite the region."* Give it no code, no docs, no history and no self-scores. Fix the worst flaw it names in your frames first, then re-snap.

## Diagnostics (inform, never approve)

- `snap` prints console/WebGPU errors and `game.gpuMs`. The console must be clean.
- Perf is a budget checked on real hardware at Stage 3 (see the repo targets). It is not taste.
- Numbers only *confirm* a defect you already saw in a frame, for example measuring highlight brightness per region after noticing "everything reads the same". Every investigation must target a defect visible in a frame; no statistical rabbit holes.
- Freezing animation for clean comparison shots is fine. Building infrastructure for it is not the work.

## Never

- Build scripted playtest bots, seeded input traces, stuck-rate metrics or numeric approval gates.
- Approve work from numbers, plans, overhead views, unit tests or prose alone.
- Compare against your own previous build. Compare against the references (Git holds history).
- Paste reference or concept art into the game as a backdrop, skybox or billboard to fake the match.
- Over-claim. Say what your evidence cannot prove ("parity is the director's call"; "not verified on a physical phone"), and disclose any requested technique you skipped.
