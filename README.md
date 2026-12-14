This repository presents an early prototype of Algorithmic Pattern of Pinball Wizardry in TidalCycles, a conceptual model in which gameplay is formalized as a symbolic ball state system that generates musical patterns. The project develops in four phases: (1) defining a minimal gesture vocabulary (“flippers”), (2) modeling gameplay as a discrete ball-based state machine, (3) specifying the algorithmic pattern in pseudocode, and (4) implementing the final generative mapping in TidalCycles. This HTML demo visualizes the first conceptual stage of the framework and serves as a foundation for subsequent visual illustrations and working Tidal code to be published in GamePuls.

## Next milestone: Minimal ball-state contract

Define one symbolic ball moving through the prototype’s existing zone graph. Keep the current controls, visual trace, and mapping preview; this milestone establishes their shared state and event rules. It does not add realistic physics or a new table model.

### Essential states

**Ball zone** — exactly one current zone:

`launch`, `leftLane`, `rightLane`, `bumperA`, `bumperB`, `drain`

**State values** — retain the prototype’s existing values:

- `energy`
- `risk`
- `combo`
- `lastEvent`

The active zone is the ball’s authoritative location. `drain` is terminal until reset.

### Events

- `LAUNCH`: move from `launch` into either lane.
- `FLIPPER_LEFT` / `FLIPPER_RIGHT`: in the matching lane, register a hit and move to its bumper. A mismatched flipper press does not count as a hit.
- `ROLL`: continue or cross between lanes without a successful flipper hit.
- `BUMPER_A` / `BUMPER_B`: rebound from the bumper to its lane.
- `NUDGE`: apply the existing nudge bias to lane movement and risk/energy.
- `DRAIN`: move the ball to `drain`.
- `TILT_RESET`: return to `launch` and restore the initial energy, risk, and combo values.

Keep the existing probabilistic transitions for launch, lane crossing, and drain. A transition emits one event that describes what happened; a button press alone is not necessarily a hit.

### Observable outputs

After each transition, the prototype shows:

- The current zone and animated ball position/trace.
- The input gesture and resulting event.
- Current energy, risk, and combo.
- The existing mapping preview: density, pitch, timbre, and chaos.
- A matching event-log entry.

The HUD, state panel, event log, and ball trace should all describe the same transition result.

### Acceptance checks

- Starting play moves the ball from `launch` into one of the two lanes.
- A left-flipper hit from `leftLane` reaches `bumperA`; a right-flipper hit from `rightLane` reaches `bumperB`.
- A mismatched flipper press is not reported as a successful hit and does not increase the hit combo.
- Bumpers return the ball to their associated lane; a drain transition sets the zone to `drain`.
- While drained, L/R/N cannot move the ball back into play. `TILT_RESET` restores the initial values and returns the ball to `launch`.
- Each transition produces one log entry, and the zone/event shown in the HUD and state panel agree with it.
- Existing energy/risk bounds and mapping-preview calculations remain in effect.

### Out of scope

Realistic ball physics, scoring, multiple balls, additional table zones, detailed tilt rules, and TidalCycles/audio implementation.


## PlayPulse research programme

This repository is a core subproject of [PlayPulse](https://github.com/pekollik/PlayPulse). See the central research roadmap and the related [Kraftwerk instrumentation study](https://github.com/pekollik/Kraftwerk).
