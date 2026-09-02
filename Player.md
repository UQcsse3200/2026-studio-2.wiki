# Player

The player entity is built by `PlayerFactory.createPlayer()`. It's composed of components that communicate through the entity's event system rather than calling each other directly. Input components fire events, and behaviour components listen for them.

## Controls

| Input Action | Description |
|---|---|
| A / D or arrow keys | Walk |
| Space | Jump |
| Shift | Sprint |
| Left click | Melee attack toward cursor |
| Right click | Fire selected arrow toward cursor (hold to charge) |
| Q | Cycle arrow type (standard, grapple) |

## Movement

`PlayerActions` handles walking, jumping and sprinting. It applies horizontal impulses toward a target velocity rather than setting velocity directly, so movement accelerates rather than snapping.

Air control is reduced to 10% of ground control (`AIR_CONTROL`). This stops a fast landing from a grapple swing being instantly wiped when you press a movement key mid flight.

Ground detection casts a short ray downward from the player's feet, filtered on `PhysicsLayer.SOLID`. Jumping only works when this returns true, unless you're grappling.

While grappling, walking input is redirected into the swing rather than driving `updateSpeed()`, so the pendulum momentum isn't overwritten.

## Attacking

Attacks are split across two systems.

Melee (`MeleeComponent`) fires on left click. It raycasts `RANGE` units in the aim direction filtered on `PhysicsLayer.NPC`, and damages the first enemy hit via `CombatStatsComponent.hit()`. Damage comes from the player's own combat stats. `MeleeRenderComponent` draws a brief slash along the same line.

Ranged attacks go through `ArrowSelectionComponent`, which tracks the equipped arrow type and routes the `"shoot"` event to either `"primaryAttack"` (standard arrow, handled by `PlayerAttackComponent` and `BowComponent`) or `"grappleFire"`.

`PlayerAttackComponent` implements a strategy pattern. It holds an `AttackBehaviour` and delegates to it, so weapons can be swapped at runtime via `setActiveAttack()` without changing the input system.

### Bow charge up

Holding the fire button charges the shot. Arrow velocity starts low and scales linearly with charge time up to a two second maximum, with a 0.2 second cooldown enforced between shots. Releasing fires at whatever velocity has been built up.

## Grapple

`GrappleComponent` fires a projectile rather than an instant raycast:

1. `fire()` spawns a grapple arrow via `ProjectileFactory.createGrappleArrow()` and starts a cooldown
2. The arrow carries a `GrappleArrowComponent`, which watches for collisions with terrain
3. On impact it calls `attachTo()` on the player's grapple, passing the hit body and point
4. `GrappleComponent.update()` builds a Box2D `DistanceJoint` on the next frame
5. The player swings, and movement keys apply tangential force to pump the arc
6. Releasing the mouse or jumping detaches, preserving momentum

The joint is deferred because Box2D locks its world during a physics step, so creating a joint inside a collision callback throws an assertion. The attachment is queued and built in `update()` instead.

A `DistanceJoint` is used rather than a `RopeJoint` because the fixed length keeps the player on the arc. A rope joint allows slack, which produces a fall then jerk motion rather than a pendulum.

`GrappleRenderComponent` draws the rope line between player and anchor while attached.

## Health and damage

The player has health, lives, and invincibility frames after taking a hit. On death the game returns to the main menu.

Damage is applied through `CombatStatsComponent.hit()`, which calculates damage from the attacker's base attack rather than setting health directly.

## Animation

Player sprites are driven by an atlas (`player.atlas`) with sprite sheets for each state:

| Sheet | State |
|---|---|
| `player_idle.png` | Standing still |
| `player_walk.png` | Walking |
| `player_run.png` | Sprinting |
| `player_jump.png` | Airborne |
| `player_hurt.png` | Taking damage |

Animations are registered in `PlayerFactory` and triggered by events fired from the movement and combat components.

## Components

| Component | Responsibility |
|---|---|
| `PlayerActions` | Walking, jumping, sprinting, ground detection |
| `KeyboardPlayerInputComponent` | Translates keys and clicks into events |
| `MeleeComponent` | Close range raycast attack |
| `BowComponent` | Fires standard arrows, handles charge up |
| `PlayerAttackComponent` | Routes attacks to the active `AttackBehaviour` |
| `ArrowSelectionComponent` | Tracks and switches arrow type |
| `GrappleComponent` | Fires the grapple, manages the swing joint |
| `GrappleArrowComponent` | Rides the arrow, attaches on impact |
| `CombatStatsComponent` | Health, lives, damage handling |
| `PlayerStatsDisplay` | Health and lives UI |
| `MeleeRenderComponent` | Draws the melee slash |
| `GrappleRenderComponent` | Draws the rope |
| `AnimationRenderComponent` | Plays sprite animations |

## Events

| Event | Fired by | Handled by |
|---|---|---|
| `walk` / `walkStop` | Input | `PlayerActions` |
| `jump` | Input | `PlayerActions` |
| `sprint` / `sprintStop` | Input | `PlayerActions` |
| `melee` | Input | `MeleeComponent`, `MeleeRenderComponent` |
| `shoot` / `stopShoot` | Input | `ArrowSelectionComponent` |
| `cycleArrow` | Input | `ArrowSelectionComponent` |
| `primaryAttack` | `ArrowSelectionComponent` | `PlayerAttackComponent` |
| `grappleFire` / `grappleRelease` | `ArrowSelectionComponent` | `GrappleComponent` |
| `grappleSwing` | `PlayerActions` | `GrappleComponent` |
| `attackAnimation` | `BowComponent` | Animation controller |

## Camera

`KeyboardPlayerInputComponent` needs a `CameraComponent` to convert screen clicks into world space aim directions. `ForestGameArea.spawnPlayer()` passes this in via `setCameraComponent()`. Without it, `getAimDirection()` returns null and mouse input does nothing.

## Physics layers

The player uses `PhysicsLayer.PLAYER` for its hitbox. Grapple arrows and ground checks filter on `PhysicsLayer.SOLID`, which combines the terrain layers. Melee filters on `PhysicsLayer.NPC` so it only hits enemies.

## Tuning

| Constant | Class | Purpose |
|---|---|---|
| `JUMP_FORCE` | `PlayerActions` | Upward impulse on jump |
| `MAX_SPEED` | `PlayerActions` | Target walking velocity |
| `SPRINT_MULTIPLIER` | `PlayerActions` | Speed multiplier while sprinting |
| `AIR_CONTROL` | `PlayerActions` | How much steering you get mid air |
| `SWING_FORCE` | `GrappleComponent` | Force applied when pumping the swing |
| `MAX_SWING_SPEED` | `GrappleComponent` | Cap so you can't pump indefinitely |
| `SWING_DAMPING` | `GrappleComponent` | How fast the swing bleeds off |
| `GRAPPLE_COOLDOWN` | `GrappleComponent` | Seconds between grapple shots |
| `RANGE` | `MeleeComponent` | Melee reach |
| `GRAPPLE_ARROW_SPEED` | `ProjectileFactory` | Grapple arrow travel speed |
| `GRAPPLE_ARROW_RANGE` | `ProjectileFactory` | How far the grapple arrow flies |

## Testing

Covered:

- `KeyboardPlayerInputComponentTest` verifies event firing for keys and mouse buttons
- `ArrowSelectionComponentTest` verifies arrow routing, cycling and conditional grapple release
- `GrappleArrowComponentTest` verifies layer filtering, single attachment and the null grapple guard
- `GrappleComponentTest` verifies guard clauses when detached
- `GrappleRenderComponentTest` verifies construction in a headless environment
- `BowComponentTest` and `PlayerAttackComponentTest` verify attack delegation and projectile spawning
- `ArrowProjectileComponentTest` covers movement, collisions, damage, range expiry and cleanup
- `PlayerAtlasTest` and `AnimationRenderComponentTest` cover animation setup

Not covered: joint physics, swing tangent maths, and actual rendering. These need a real physics world or a graphics context.

`ArrowRenderComponent` depends on the libGDX graphics context so it can't be unit tested. Verify manually by launching the desktop game and checking that arrows spawn from the player, point toward the cursor, travel correctly, and disappear on collision or at maximum range.
