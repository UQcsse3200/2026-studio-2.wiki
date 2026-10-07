# Grapple System

## Introduction

This page documents the Sprint 3 implementation in [PR #196](https://github.com/UQcsse3200/2026-studio-2/pull/196), [PR #211](https://github.com/UQcsse3200/2026-studio-2/pull/211) and [PR #229](https://github.com/UQcsse3200/2026-studio-2/pull/229). Earlier revision-specific test results are retained as historical evidence.

The Grapple System lets the player fire a hook at terrain and swing from it as a pendulum. It reuses the projectile pipeline built for the bow, so the grapple is a physical arrow that travels and lands rather than an instant raycast.

Swinging is driven by Box2D physics rather than scripted motion, so momentum carries naturally into jumps and releases.

## Controls

| Input | Action |
| --- | --- |
| Inventory selection controls | Select a rope arrow |
| Hold right click | Charge the grapple and display its trajectory preview |
| Release right click | Fire the grapple |
| Space while attached | Release with an upward boost |
| A/D while attached | Pump the swing |
| W/S while attached | Climb or descend |

Rope arrows are not consumed. Once attached, the player does not need to hold right click to remain connected.

## Architecture

`ItemUseComponent` routes the selected rope arrow into the grapple charge and release path. The bow and grapple share `BowCharge`, keeping their charge response consistent.

`GrappleArrowComponent` handles projectile contact and attachment. `GrappleComponent` owns the rope path, attachment state, swing and climbing behaviour. Rendering components display the aiming arc, travelling rope and attached path.

The projectile and rope have separate responsibilities: terrain contact identifies an attachment, while the grapple component manages the player constraint and wrapped path.

```mermaid
flowchart LR
    Input["Input / ItemUseComponent"] -->|charge and release| Grapple["GrappleComponent"]
    Grapple --> Charge["BowCharge"]
    Grapple --> Factory["ProjectileFactory"]
    Factory --> Arrow["GrappleArrowComponent"]
    Arrow -->|contact and attachment| Grapple
    Grapple --> Rope["Rope constraint and wrapped path"]
    Grapple --> Renderer["GrappleRenderComponent"]
```

## Grapple Lifecycle

1. Holding right click starts an accepted charge and its draw animation.
2. The trajectory preview displays the expected flight arc.
3. Releasing fires the arrow with charge-dependent speed.
4. The rope follows the arrow during flight and records bends around terrain.
5. A valid terrain contact attaches the rope and preserves the wrapped path.
6. Attachment clears the firing cooldown.
7. Jumping releases the rope with an upward boost.
8. Respawning clears charging, the flying arrow and the attached rope.

A request rejected by cooldown does not start the draw animation. Attachment persists independently of whether right click remains held.

### Swing Physics

The rope constrains maximum distance while allowing slack when the player moves closer to the anchor. An anchor below the player therefore does not force movement around a fixed-radius arc.

Swing input accounts for the player’s position relative to the anchor, including positions above it. Movement remains physics-driven so momentum carries into release.

### Movement Integration

While attached, `PlayerActions` redirects walking input into the swing rather than calling `updateSpeed()`. Without this, the impulse that snaps horizontal velocity to walking speed would cancel the pendulum every frame. The same guard applies in `stopWalking()`, `sprint()` and `stopSprinting()`.

Air control is reduced to 10% of ground control so a fast landing from a swing isn't immediately wiped when a movement key is pressed.

Jumping while attached releases the rope and adds an upward impulse scaled by `ROPE_JUMP_MULTIPLIER` on top of existing velocity, so swinging fast and jumping at the bottom of the arc launches the player properly.

### Terrain Wrapping and Rope Climbing

The rope tracks bends during projectile flight and preserves them when attachment completes. Its path remains consistent across the transition from a flying arrow to an attached rope.

Corner-climbing targets are tracked separately from rope bends. This allows the player to negotiate terrain corners without replacing the contact geometry that describes the wrapped rope.

When extending climbing behaviour, preserve the distinction between the player’s movement target and the rope’s persistent contact path.

## Tuning

| Constant | Class | Value | Purpose |
|---|---|---|---|
| `SWING_FORCE` | `GrappleComponent` | 7 | Tangent force multiplier, scaled by player mass |
| `MAX_SWING_SPEED` | `GrappleComponent` | 7 | Cap on pumped speed |
| `SWING_DAMPING` | `GrappleComponent` | 0.5 | How fast the swing decays |
| Release damping | `GrappleComponent` | Saved pre-grapple value | Restore drag after letting go |
| `GRAPPLE_COOLDOWN` | `GrappleComponent` | 2s | Firing cooldown; cleared on attachment |
| `ROPE_JUMP_MULTIPLIER` | `PlayerActions` | 0.7 | Upward kick when jumping off |
| `AIR_CONTROL` | `PlayerActions` | 0.1 | Steering while airborne |
| `GRAPPLE_ARROW_SPEED` | `ProjectileFactory` | 22 | Base speed before charge scaling |
| `GRAPPLE_ARROW_RANGE` | `ProjectileFactory` | 50 | Distance from live shooter position |

## Testing

Automated coverage includes:

- Charge acceptance, firing and cooldown behaviour.
- Shared bow and grapple charge-curve behaviour.
- Slack rope and swing direction.
- Wall-face attachment from different approach angles.
- Flight-time wrapping and bend preservation.
- Climbing around terrain corners.
- Respawn cleanup.
- Rope, preview and arrow rendering.
- The 16-contact path limit.

Relevant classes include `BowChargeTest`, `GrappleComponentFiringTest`, `GrappleComponentRopeTest`, `GrappleArrowAnchorIntegrationTest`, `GrappleFlightRopeTest`, `GrappleCornerClimbTest` and `GrappleContactLimitTest`.

| Manual check | Expected result |
| --- | --- |
| Short and long charges | Different projectile speeds consistent with the preview |
| Fall towards an anchor below the player | Rope allows slack until its length constrains movement |
| Fire past terrain corners | Rope wraps during flight and retains bends on attachment |
| Climb around a corner | Player progresses around terrain without losing the wrapped path |
| Respawn while charging, during flight or while attached | No charge, projectile or rope remains active |

## Known Limitations

Wrapping is constrained by supported terrain geometry and the contact limit. Physics and rendering tests cover specific layouts; unusual terrain arrangements and combinations of movement, collision and climbing still require level playtesting.

## Relevant Development Links

- [Grappling Mechanic #30](https://github.com/UQcsse3200/2026-studio-2/issues/30)
- [Projectile/grapple PR #126](https://github.com/UQcsse3200/2026-studio-2/pull/126)
- [Sprint 2 grapple implementation](https://github.com/UQcsse3200/2026-studio-2/blob/4941dba0d34ee05956853892d6db4384d39e6d35/source/core/src/main/com/csse3200/game/components/item/weapons/bow/grapple/GrappleComponent.java)

| PR | Work |
| --- | --- |
| [#196](https://github.com/UQcsse3200/2026-studio-2/pull/196) | Regression coverage, collision fixes, maintainability and Sonar coverage reporting |
| [#211](https://github.com/UQcsse3200/2026-studio-2/pull/211) | Charged grapple, rope physics, flight wrapping and corner climbing |
| [#229](https://github.com/UQcsse3200/2026-studio-2/pull/229) | Movement, melee and animation overhaul |

## Contribution Attribution

The grapple system, swing physics, rope rendering, camera aiming, arrow switching and associated tests were implemented by Darcy Franklin (DarcyMF). The projectile pipeline the grapple arrow reuses was built by Dhiren Malik (deerainn) as part of the ranged attack system.

That original credit includes historical arrow cycling; current selection integrates the inventory system. Later work includes Rohan Shirkhedkar's hold/SOLID-layer integration and new terrain wrapping, bend persistence and W/S climbing; Tristan Sheedy's damping restoration; and Jared Smith's moving-platform integration. New grapple geometry and climb tests accompany Rohan's merged commits.

Dhiren Malik added the player-action/grapple interaction regressions and merged-input/ledge coverage; these complement the grapple component and geometry tests without reassigning their authorship.

Sprint 3 work includes Darcy Franklin’s charged firing, trajectory preview and slack-rope behaviour; Rohan Shirkhedkar’s flight-rope tracking, preserved bends and corner climbing; and Dhiren Malik’s lifecycle, contact-limit and rendering regressions.
