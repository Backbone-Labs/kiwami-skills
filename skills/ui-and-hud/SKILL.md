---
name: ui-and-hud
description: Design and verify game HUDs, world prompts, input glyphs, telemetry, stacked menus and focus. Use at Gate 1 for action readability and Gate 4 for contrast, motion and device proof.
---

# UI and HUD (Gates 1 & 4)

Every 3D demo/game must compose existing Kiwami blocks (`lighting`, `materials`, `foliage`, `character`, `audio`, `hud`, `debug-hud`) instead of hand-rolling; only hand-roll what is not supported by an existing block.

## Gate 1 · Make the decision readable

Start with [reference forensics](../reference-forensics/SKILL.md). Find a frame
where an alert competes with the player's next action. Mark the optical center,
nearest interactable, warning, health and equipment. Record the game tick that
changes each value. Keep the original frame dimensions and input family.

Install the [HUD block](https://kiwami-studio.pages.dev/blocks/hud) with
`npx kiwami-studio add hud`. Mount once in the positioned canvas container.
Register actions on `game.input` and pass world points in metres. In a packed
project the SDK modules live under `kiwami-studio/ui` and `kiwami-studio/input`.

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

Choose one note for the current problem.

| Symptom | Read |
|---|---|
| Markers drift on ultrawide, text collides or corners vanish in portrait | [Screen zones](references/hud-ergonomics-and-screen-zones.md) |
| Wrong cap after rebinding, stale holds or prompts through walls | [World prompts and input glyphs](references/world-prompts-and-input-glyphs.md) |
| Counts jump, damage blends into sky or menus leak gameplay input | [Widgets, motion and menus](references/widgets-motion-and-menus.md) |

## Gate 4 · Verify in motion

Replay the decision on the production WebGPU canvas. Include a bright transition,
a dark interior, a device change and a canceled hold. Inspect a clean recording
and matching lane guides at native DPR. Check the smallest supported viewport,
large text, reduced motion and asymmetric insets. Confirm menu dismissal restores
control without committing the interrupted action.

Hand off the input trace, clean and diagnostic frames, binding map, lane policy,
contrast tokens and ownership of every state change.
