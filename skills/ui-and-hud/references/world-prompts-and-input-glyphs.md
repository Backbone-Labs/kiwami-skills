# World prompts and input glyphs

## Trigger

Looking between nearby targets steals a hold, an action appears through a wall,
or switching controllers leaves the wrong button on screen.

## Trap

Depth sorting cannot establish visibility. A button index identifies a physical
location. Its printed legend varies by family. Parsing a sentence loses both
the binding identity and the phase of an action.

## Proven mechanism

1. Submit stable `WorldCue` IDs with a signed vertical offset, an action range
   and a visibility test against gameplay geometry. Use persistent edge cues
   for navigation. A clamped waypoint keeps direction and loses its verb.
2. Let `WorldPromptLayer` rank eligible targets by priority, aim and proximity.
   Keep a noun in world space and the verb in the interaction lane. Test above,
   right, left and below with a 12 px gap from the dot. If all fail, keep the dot.
   When placing cues directly, draw the slots from the returned `report.frame`
   so a directional hit can move the warning and interaction together.
3. Read `input.getBindingGlyph(actionId)` after context arbitration. West reads
   X on Xbox, square on PlayStation and Y on Nintendo. Check the fallback
   and accessible label. A blocked action returns null.
4. Bind a hold trigger once. Drive `createHoldRing` from normalized input
   progress. `WorldPromptLayer` follows one physical press through completion.
   For custom prompts, `input.getBindingState(actionId)` exposes the glyph,
   press ID and trigger state. Changing the preview changes only the artwork.
   Cancel on release, occlusion, removal, loss of focus or rebinding that control.

## Proof

Hold halfway, introduce a competing target and then occlude the first. Continuing
to press must never activate the second. Rebind to Shift, switch controller
families, compare Touch tap and hold, then complete once. Rotate a waypoint
behind the camera and inspect both edge crossings. Do it yourself in the running build.

## Evidence

Compare the [elevator prompt](https://interfaceingame.com/screenshots/halo-infinite-interact/)
with the [target name crossed by a damage arc](https://www.halopedia.org/File:HINF_Disruptor_vs_Tremonius.png).
The [standard gamepad mapping](https://www.w3.org/TR/gamepad/#remapping) describes
physical locations. The [SVG stroke model](https://www.w3.org/TR/SVG2/painting.html#StrokeDashing)
defines the dash offset used for the clockwise sweep.
