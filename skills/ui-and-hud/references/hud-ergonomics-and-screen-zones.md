# HUD ergonomics and screen zones

## Trigger

A cue clears aim on desktop but covers the reticle on a phone, or corner
telemetry drifts inward as the display gets wider.

## Trap

Three anchors move independently. A camera projects into the entire viewport,
peripheral groups live inside usable bounds, and alerts follow the optical axis.
Padding the root and every anchor spends the same margin twice.

## Proven mechanism

- Resolve CSS dimensions once with `resolveHudFrame`. Subtract OS insets first.
  Keep `edge` for height-based perimeter spacing. Use `centered16x9` to cap
  usable width at 16/9 of usable height, centered within those bounds.
- Put decoration inside action (4% of the short side) and essential text inside
  title (at least 5% per axis). Give an Anchor an explicit inset only for extra space.
- Keep a 5% height radius around aim. Put a short warning 8% below center and
  the latched action 20% below. Reserve the active directional sector first.
  Order vitals, equipment, navigation and detail before incidental labels.
- In portrait, shrink the corners, collapse secondary text and let long verbs
  wrap with the cap visible. Keep the camera projection and aim fixed.

## Proof

Compare both policies at 3440 × 1440. The action edge moves from 57.6 to
497.6 CSS px with zero system insets. Aim stays at (1720, 720). Snap again at
390 × 844 and 844 × 390 with DPR 3 and asymmetric insets. Inspect final
label rectangles and identify every collapsed lane in the snaps.

## Evidence

The left border sits 53 px from the edge in both the [2560-wide capture](https://steamcommunity.com/sharedfiles/filedetails/?id=3855735002)
and [3440-wide capture](https://steamcommunity.com/sharedfiles/filedetails/?id=3855747671)
at 1440 high. The 4% margin is a Kiwami default. The [CSS environment specification](https://www.w3.org/TR/css-env-1/#safe-area-insets)
defines which insets the browser supplies.
