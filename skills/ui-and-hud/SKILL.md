---
name: ui-and-hud
description: Use when the HUD is unreadable, cluttered, off-style or fighting the frame, prompts or glyphs get missed, or menus lose focus. Designs and verifies HUDs, world prompts, input glyphs, telemetry and stacked menus in the game's chosen style, at Stage 1 for readability and Stage 3 for contrast, motion and devices.
---

# UI and HUD (Stage 1 readability, Stage 3 polish)

The HUD serves the next decision and speaks the game's visual language: a diegetic minimal HUD, a loud arcade one, or a retro bitmap one are all valid if the style bible says so.

**Native HUD:** it is made of the game's own type, edges, palette and texture, never web-app chrome (pill buttons, system fonts, settings rows). Web-app UI alone makes a frame read as a demo.

## Stage 1 · Make the decision readable

Open 2–3 HUD frames from shipped games in `refs/` (see [art-direction](../art-direction/SKILL.md)). Find a frame where an alert competes with the player's next action and note where the eye goes first: optical centre, nearest interactable, warning, health, equipment. Use [reference-forensics](../reference-forensics/SKILL.md) only if a timing or placement cue is disputed.

Install a HUD block (`npx kiwami-studio add hud`, or `hud-shooter` / `hud-racer` for those genres). Mount once in the positioned canvas container. Register actions on `game.input` and pass world points in metres. SDK modules live under `kiwami-studio/ui` and `kiwami-studio/input`.

```ts
import { createHud } from "./kiwami/hud/index.js"

const hud = createHud(game.canvas.parentElement!, game)
const stop = game.onUpdate(dt => {
  const { focus } = hud.update(dt, { cues, health, shield, warning })
  if (focus?.activated) interact(focus.targetId)
})
// On scene exit
stop()
hud.dispose()
```

Argument order differs between blocks: `hud.update(dt, state)`, but `hud-shooter`'s `update(state, dt)`. Pass `dt` to `hud-shooter` too, or it falls back to its untimed legacy path. Read the installed block's `index.ts` before wiring.

| Symptom | Read |
|---|---|
| Markers drift on ultrawide, text collides, corners vanish in portrait | [Screen zones](references/hud-ergonomics-and-screen-zones.md) |
| Wrong cap after rebinding, stale holds, prompts through walls | [World prompts and input glyphs](references/world-prompts-and-input-glyphs.md) |
| Counts jump, damage blends into sky, menus leak gameplay input | [Widgets, motion and menus](references/widgets-motion-and-menus.md) |

## Stage 3 · Verify in motion

Run the [playtest](../playtest/SKILL.md) loop with the HUD on: snap a bright scene, a dark interior and phone portrait beside the HUD refs, then play through a device change, a cancelled hold, and opening and dismissing a menu. Check the smallest viewport, large text and reduced motion. Dismissing a menu must restore control without firing the interrupted action.
