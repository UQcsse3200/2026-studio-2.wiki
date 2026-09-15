# Player Movement

## Introduction

The Player Movement System handles walking, sprinting, jumping and ground detection for a side-on platformer. Movement is impulse-driven through Box2D rather than setting position directly, so the player accelerates, carries momentum, and interacts properly with gravity and collisions.

## Controls

| Input | Action |
|---|---|
| A / D or arrow keys | Walk left or right |
| Shift | Sprint while held |
| Space | Jump (only when grounded) |
| S | Drop (only when on a ledge) |

## Architecture

### KeyboardPlayerInputComponent

Tracks which movement keys are held in a small boolean array and combines them into a single direction. Holding both left and right cancels out to zero rather than picking one:

```java
float x = 0;
if (keysHeld[LEFT]) x -= SPEED;
if (keysHeld[RIGHT]) x += SPEED;
walkDirection.set(x, 0);
```

It then fires either `"walk"` with the direction, or `"walkStop"` if the result is zero. Sprint and jump fire their own events. The input component holds no movement logic of its own.

### PlayerActions

Listens for the movement events and applies the physics. It also owns the grounded check and the paused state.

## Movement

Walking works by impulse rather than by setting velocity. Each frame the component works out the gap between current and desired horizontal velocity, and applies an impulse to close it:

```java
float desiredVelocityX = walkDirection.x * MAX_SPEED.x * speedMultiplier;
float impulseX = (desiredVelocityX - velocity.x) * body.getMass() * control;
body.applyLinearImpulse(new Vector2(impulseX, 0), body.getWorldCenter(), true);
```

Only the x component is touched. Vertical velocity is left entirely to gravity and jumping, which is what separates this from the top-down movement in the base template. Setting y here would fight gravity and break jumps.

Sprinting multiplies the target speed by `SPRINT_MULTIPLIER` while Shift is held. It doesn't apply an impulse of its own, it just raises the ceiling that walking accelerates toward.

## Air Control

The `control` multiplier scales how much of the velocity gap is closed each frame:

```java
float control = isGrounded ? 1f : AIR_CONTROL;
```

On the ground it's full, so movement feels responsive. In the air it drops to 10%, so the player can steer slightly but can't instantly change direction. This matters most when landing from a grapple swing at high speed, where full air control would snap the player back to walking pace the moment a direction key was pressed.

## Jumping

Jumping applies a single upward impulse and only works when grounded:

```java
if (isGrounded) {
  body.applyLinearImpulse(new Vector2(0, JUMP_FORCE), body.getWorldCenter(), true);
  isGrounded = false;
}
```

`isGrounded` is cleared immediately so a single press can't be double-counted before the next physics step updates the raycast.

Jumping while attached to a grapple releases the rope instead, adding a smaller upward kick on top of the existing swing velocity.

## Ground Detection

A short ray is cast downward from the player's feet each frame:

```java
Vector2 position = entity.getCenterPosition();
float halfHeight = entity.getScale().y / 2f;
Vector2 rayStart = position.cpy().sub(0, halfHeight);
Vector2 rayEnd = rayStart.cpy().sub(0, 0.15f);
```

Two details matter here. The ray starts at the feet rather than the centre, otherwise it never leaves the player's own collider and always reports false. And it filters on `PhysicsLayer.SOLID`, so the player can jump off any solid terrain rather than only the ground layer.

## Pausing

`PlayerActions` listens for `"togglePaused"` and stops accepting walk input while paused. Existing movement is halted through `stopWalking()` rather than freezing the body, so physics continues to run.

## Events

| Event | Fired by | Handled by |
|---|---|---|
| `walk` | Input | `PlayerActions` |
| `walkStop` | Input | `PlayerActions` |
| `jump` | Input | `PlayerActions` |
| `sprint` / `sprintStop` | Input | `PlayerActions` |
| `togglePaused` | Pause menu | `PlayerActions` |
| `grappleSwing` | `PlayerActions` | `GrappleComponent` |

## Tuning

| Constant | Value | Purpose |
|---|---|---|
| `MAX_SPEED` | 5 | Target walking velocity in metres per second |
| `SPRINT_MULTIPLIER` | 1.75 | Speed multiplier while sprinting |
| `JUMP_FORCE` | 5 | Upward impulse on jump |
| `AIR_CONTROL` | 0.1 | Fraction of steering available mid air |
| `ROPE_JUMP_MULTIPLIER` | 0.7 | Scales the jump when leaving a grapple |

## Testing

Automated tests cover:

- Walk events firing with the correct direction for A, D and the arrow keys
- Walk stopping when keys are released
- Jump firing on Space
- Sprint and sprint stop firing on Shift press and release

Relevant test class: `KeyboardPlayerInputComponentTest`

The physics itself isn't unit tested, as impulses and raycasts need a live Box2D world. Verify manually by running the desktop game and checking that the player accelerates rather than snapping to speed, sprinting is noticeably faster, jumping only works from the ground, and air control is limited while falling.

`TestFloorFactory` spawns a temporary platform for testing jump and gravity before real terrain exists.

## Known Limitations

If the game window loses focus while a movement key is held, `keyUp` never fires and the key stays registered as held, so the player keeps walking until it's pressed and released again.

There is no coyote time or jump buffering, so jumps must be timed precisely at the edge of a platform.

Movement is horizontal only. Ladders, crouching and vertical traversal beyond jumping and grappling are not implemented.

## Relevant Development Links

- [Player Movement #27](https://github.com/UQcsse3200/2026-studio-2/pull/27)

## Contribution Attribution

Player movement, sprinting, jumping, ground detection and air control were implemented by Darcy Franklin (DarcyMF).
