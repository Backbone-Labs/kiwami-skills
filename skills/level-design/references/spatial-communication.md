# Spatial communication

## Trigger
The layout connects on a `1:500` or `1:200` blueprint, yet players hesitate, miss turns, lose orientation, or fail to recognize cover, hazards, lanes, or objectives at eye height in motion.

## Trap
Plan-view clarity hides eye-height occlusion. A lane tuned to standing eyes reads like a trench when crouched; a racing apex visible from above hides behind a crest at cockpit height. Leaning on HUD arrows, forced camera pans, or future art to rescue unreadable clay geometry locks structural confusion into the level.

## Proven Mechanism
1. **Privileged perspective before commitment:** Show the spatial problem before demanding the solution. Use elevation, natural turns, and architectural or terrain framing so players read the objective, threat, or branch from a safe vantage before crossing the point of no return—without overriding camera control.
2. **Compression, framing, and Ring 3 macro landmarks:** Alternate tight compression (narrows, doorways, ridges) that hides the next beat with open release overlooks that present choice. Frame a distinct distant **landmark** early along the golden path to anchor the player's cognitive map across turns and vertical transitions.
3. **Leading lines & figure-ground separation:** Align floor edges, wall silhouettes, value contrast, and repeating bays toward exits and objectives. Ensure interactive geometry (climbable ledges, breachable doors, cover, track apexes, RTS high-ground ramps, fighting stage corners) reads distinctly against background massing in pure clay—never depend on textures to explain rules.
4. **Consistent affordance language:** Standardize geometric dimensions and silhouettes for every interactive class (climbable lip height, hard vs. partial cover, traversable gap, hazard edge). If a ledge looks climbable or a passage looks enterable, it must work; otherwise block it unmistakably with solid mass.
5. **Eye-height sightline & timing probes:** Cast visibility rays from every active camera/posture height (e.g., standing and crouched eyes, vehicle cockpit, or tactical camera bounds) to the next cue or refuge, and from observers/threats to the moving player body for continuous protection. Measure `t_reveal − t_last_viable_input` at real approach speed (`d = v × t_decision`); if the margin is negative, move the reveal earlier before widening the entire lane.

## Hard Proof Gate
- Replay the seeded input bot at minimum and maximum approach speeds. Save `1 m Metric Clay` eye-height plates at **first cue** and **last viable input** across active postures/camera modes.
- Assert positive decision-to-input margin (`> 0 s`) on every mandatory turn, jump, stealth move, or cover transition, zero camera overrides, and unmistakable first-cue visibility without HUD markers.

## Evidence
Grayboxes that passed top-down connectivity still failed live runs whenever `t_reveal − t_last_viable_input < 0` or crouched sightlines dropped below cover sills; moving the reveal sightline in clay eliminated hesitation before any art entered the scene.
