# Grapple System

## Introduction

The Grapple System lets the player fire a hook at terrain and swing from it as a pendulum. It reuses the projectile pipeline built for the bow, so the grapple is a physical arrow that travels and lands rather than an instant raycast.

Swinging is driven by Box2D physics rather than scripted motion, so momentum carries naturally into jumps and releases.

## Controls

| Input | Action |
|---|---|
| Q | Cycle between standard and grapple arrows |
| Right click | Fire the selected arrow toward the cursor |
| Release right click | Detach from the rope |
| Space (while attached) | Jump off the rope, keeping momentum |
| A / D (while attached) | Pump the swing |

## Architecture

### ArrowSelectionComponent

Tracks which arrow type is equipped and routes the generic `"shoot"` event to the right system:

```java
void shoot(Vector2 direction) {
  if (selected == ArrowType.GRAPPLE) {
    entity.getEvents().trigger("grappleFire", direction);
  } else {
    entity.getEvents().trigger("primaryAttack", direction);
  }
}
```

The input component doesn't know which arrow is selected, in the same way it doesn't know which weapon is equipped.

### Camera aiming

The grapple is aimed with the mouse, which means converting a screen pixel into a world-space direction. `KeyboardPlayerInputComponent` does this by unprojecting the click through the active camera:

```java
Camera camera = cameraComponent.getCamera();
Vector3 worldPosition = camera.unproject(new Vector3(screenX, screenY, 0f));
return new Vector2(worldPosition.x, worldPosition.y).sub(entity.getCenterPosition());
```

`unproject()` runs the camera transform backwards, accounting for camera position, zoom and viewport size, so the result stays correct as the camera moves or the window resizes. Subtracting the player's position turns that world point into a direction to fire along.

The camera is passed in rather than looked up globally. `MainGameScreen` hands `renderer.getCamera()` to the `ForestGameArea` constructor, which passes it to the input component in `spawnPlayer()`:

```java
KeyboardPlayerInputComponent input = newPlayer.getComponent(KeyboardPlayerInputComponent.class);
if (input != null) {
  input.setCameraComponent(cameraComponent);
}
```

If the camera is never set, `getAimDirection()` returns null and mouse input is ignored rather than crashing.

### GrappleComponent

Owns the grapple lifecycle. It listens for `grappleFire`, `grappleRelease` and `grappleSwing`, spawns the arrow, builds the joint, and applies swing force.

### GrappleArrowComponent

Rides on the fired arrow. On collision it checks the hit fixture's layer against `OBSTACLE | GROUND`, and if it matches, calls back to the shooter's grapple:

```java
grapple.attachTo(other.getBody(), entity.getCenterPosition());
```

The arrow doesn't build the joint itself. Box2D locks its world during a physics step, so creating a joint inside a collision callback throws an assertion. The attachment is queued and built on the next frame instead.

### GrappleRenderComponent

Draws a brown rope line between the player and the anchor point while attached. Uses `ShapeRenderer` rather than a texture, created lazily on first draw so the component can be constructed in headless tests.

## Grapple Lifecycle

1. `fire()` spawns a grapple arrow through `ProjectileFactory.createGrappleArrow()` and starts a two second cooldown
2. The arrow travels using the same `ArrowProjectileComponent` as standard arrows, but with no `CombatStatsComponent` so it deals no damage
3. On terrain collision, `GrappleArrowComponent` queues the attachment
4. `GrappleComponent.update()` builds a Box2D `DistanceJoint` between the anchor body and the player
5. The player swings under gravity, with movement keys applying tangential force
6. Releasing the button or jumping destroys the joint, preserving velocity

The cooldown is only set on a successful shot, so pressing the button while it's active doesn't extend the wait. `fire()` also returns early if already attached, so you can't stack ropes.

## Swing Physics

A `DistanceJoint` is used rather than a `RopeJoint`. A rope joint enforces a maximum length but allows slack, which produces a fall then jerk motion. A distance joint holds a fixed length, keeping the player on the arc so momentum carries to the other side like a real pendulum.

`frequencyHz` and `dampingRatio` are both zero, making the rope a rigid rod rather than a spring. `collideConnected` is true so the player still collides with the surface they grappled.

Swing force is applied perpendicular to the rope rather than horizontally, so it stays effective high in the arc:

```java
Vector2 r = entity.getCenterPosition().sub(anchorPoint);
Vector2 tangent = direction > 0 ? new Vector2(-r.y, r.x).nor() : new Vector2(r.y, -r.x).nor();
```

The joint pivots from the player's centre of mass (`getLocalCenter()`) so the pendulum hangs evenly. `setFixedRotation(true)` stops the player spinning on the rope.

While attached, linear damping is set to `SWING_DAMPING` so the swing decays. On release it resets to `RELEASE_DAMPING` (currently zero) so launch momentum survives.

A speed cap stops the player pumping indefinitely, and a zero direction means no force is applied, letting the pendulum swing freely when no key is held.

## Movement Integration

While attached, `PlayerActions` redirects walking input into the swing rather than calling `updateSpeed()`. Without this, the impulse that snaps horizontal velocity to walking speed would cancel the pendulum every frame. The same guard applies in `stopWalking()`, `sprint()` and `stopSprinting()`.

Air control is reduced to 10% of ground control so a fast landing from a swing isn't immediately wiped when a movement key is pressed.

Jumping while attached releases the rope and adds an upward impulse scaled by `ROPE_JUMP_MULTIPLIER` on top of existing velocity, so swinging fast and jumping at the bottom of the arc launches the player properly.

## Tuning

| Constant | Class | Value | Purpose |
|---|---|---|---|
| `SWING_FORCE` | `GrappleComponent` | 5 | Force applied when pumping |
| `MAX_SWING_SPEED` | `GrappleComponent` | 7 | Cap on pumped speed |
| `SWING_DAMPING` | `GrappleComponent` | 0.5 | How fast the swing decays |
| `RELEASE_DAMPING` | `GrappleComponent` | 0 | Damping after letting go |
| `GRAPPLE_COOLDOWN` | `GrappleComponent` | 2s | Seconds between shots |
| `ROPE_JUMP_MULTIPLIER` | `PlayerActions` | 0.7 | Upward kick when jumping off |
| `AIR_CONTROL` | `PlayerActions` | 0.1 | Steering while airborne |
| `GRAPPLE_ARROW_SPEED` | `ProjectileFactory` | 16 | Arrow travel speed |
| `GRAPPLE_ARROW_RANGE` | `ProjectileFactory` | 16 | Maximum arrow distance |

## Testing

Automated tests cover:

- Arrow selection routing between standard and grapple
- Cycling arrow types and wrapping back to the start
- Conditional release, so only the grapple responds to the button being let go
- Aim direction passing through unchanged
- Mouse to world aiming, and safe handling when no camera is set
- Layer filtering, so the arrow only latches onto terrain
- Single attachment per arrow
- Safe handling when the shooter has no grapple component
- Guard clauses when release or swing are called while detached
- Headless construction of the render component

Relevant test classes:

- `ArrowSelectionComponentTest`
- `GrappleArrowComponentTest`
- `GrappleComponentTest`
- `GrappleRenderComponentTest`
- `KeyboardPlayerInputComponentTest`

The joint physics and swing tangent maths aren't unit tested, as they need a real Box2D world. Verify manually by launching the desktop game, switching to the grapple with Q, firing at a wall or ceiling, and checking that the rope draws, the player swings, movement keys build momentum, and releasing or jumping preserves velocity.

`TestFloorFactory` and `TestCeilingFactory` spawn temporary black platforms for testing the grapple and jump before real terrain exists.

## Known Limitations

There is no impact effect when the arrow lands. It disappears and the rope appears in the same frame.

The grapple can attach to any terrain on the `OBSTACLE` or `GROUND` layers, so there is currently nothing stopping a player grappling past sections of a level. Restricting valid anchor points is future work and needs coordination with the map team.

Rope rendering is a straight line rather than a rope with physical sag.

`GrappleArrowComponent` filters on `OBSTACLE | GROUND` while `PlayerActions.checkGrounded()` uses `PhysicsLayer.SOLID`. These should be reconciled.

## Relevant Development Links

- [Player Movement #27](https://github.com/UQcsse3200/2026-studio-2/pull/27)
- [Grappling Mechanic #30](https://github.com/UQcsse3200/2026-studio-2/pull/30)

## Contribution Attribution

The grapple system, swing physics, rope rendering, camera aiming, arrow switching and associated tests were implemented by Darcy Franklin (DarcyMF). The projectile pipeline the grapple arrow reuses was built by Dhiren Malik (deerainn) as part of the ranged attack system.