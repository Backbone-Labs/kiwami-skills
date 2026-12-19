# Widgets, motion and menus

## Trigger

Digits shift on pickup, a flash washes out instructions, or closing a menu
also activates a nearby target.

## Trap

Smoothing authoritative numbers delays feedback. A global dark plate hides the
scene. Menu focus and gameplay target selection have separate lifetimes.

## Proven mechanism

- Commit related counts together. Use `formatHudCount`, a right-aligned run of
  fixed cells and tabular figures. Allocate enough cells for the maximum.
- Mount `createSegmentedMeter` once per stable ID. Use gameplay plate boundaries.
  Update fill immediately. Advance the delayed trail with elapsed seconds via
  `stepMeterDrain`. Keep the empty track dark. Pulse the remaining critical
  fill once per second and retain a static warning symbol under reduced motion.
- Composite `HUD_COLORS` in display sRGB after tone mapping. Pair a 1 px dark
  keyline and a two-pixel downward shadow with a feathered local strip.
  Supply scene luminance per region to strengthen the strip from 36% to 64%
  over bright patches. Include shape and text for color-independent recognition.
- For DOM menus, pass one `createScreenStack({ host, canvas, input, audio })`
  from `kiwami-studio/ui` to both blocks as `stack`. Push a child with
  `stack.push({ element, back: () => stack.pop() })`. Only the top screen
  owns navigation and the bottom legend. Back restores the initiating row.
  Freeze world updates in `onSuspendGameplay` and resume in `onResumeGameplay`.
  Keep sampling input during pause. Call `stack.dispose()` on scene exit.
  Kiwami ships no GPU (in-canvas) menu widgets; build menus in the DOM on the screen stack.

## Proof

Play and record 100 → 099 → 009 → 000. Check cell origins, the immediate fill, delayed
trail, rapid second hit and healing. Repeat against sky and dark surfaces with
motion reduced. Open a menu during a hold, navigate by pad, dismiss and release.
Verify zero gameplay activations through the modal.

## Evidence

The [elimination clip](https://interfaceingame.com/screenshots/apex-legends-eliminated/)
shows roughly one second between low-health pulses. The [count transition and flash](https://interfaceingame.com/screenshots/destiny-2-shoot-at-enemies/)
expose the cost of weak numeral contrast. Check [tabular figures](https://www.w3.org/TR/css-fonts-4/#font-variant-numeric-prop)
and [reduced motion](https://www.w3.org/TR/mediaqueries-5/#prefers-reduced-motion) in the target browser.
