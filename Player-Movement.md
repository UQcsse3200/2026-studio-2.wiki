# Player Movement

## Introduction

Reviewed 15 September 2026 against main `9fa2e67` and the open [PR #145](https://github.com/UQcsse3200/2026-studio-2/pull/145) at `594edee`. The main implementation is described below; pending changes are labelled separately.

The Player Movement System handles walking, sprinting, jumping and ground detection for a side-on platformer. Movement is impulse-driven through Box2D rather than setting position directly, so the player accelerates, carries momentum, and interacts properly with gravity and collisions.

## Controls

| Input | Action |
|---|---|
| A / D or arrow keys | Walk left or right |
| Shift | Sprint while held |
| Space | Jump (only when grounded) |
| W / S (PR #145, while grappled) | Climb / descend the rope |

There is no S-based ledge drop. In PR #145, Shift also attempts a dash on press.

## Architecture

```mermaid
flowchart LR
    Input["KeyboardPlayerInputComponent"] -->|walk / sprint / jump| Actions["PlayerActions"]
    Actions -->|impulses and dash velocity| Body["PhysicsComponent / Box2D"]
    Actions -->|ground raycast| Terrain["SOLID terrain"]
    Actions -->|grappleSwing| Grapple["GrappleComponent"]
    Actions -->|jumpStart / dash events| Animation["PlayerAnimationController"]
```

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

## Movement Lifecycle

### Walking and Sprinting

Walking works by impulse rather than by setting velocity. Each frame the component works out the gap between current and desired horizontal velocity, and applies an impulse to close it:

```java
float desiredVelocityX = walkDirection.x * MAX_SPEED.x * speedMultiplier;
float impulseX = (desiredVelocityX - velocity.x) * body.getMass() * control;
body.applyLinearImpulse(new Vector2(impulseX, 0), body.getWorldCenter(), true);
```

Only the x component is touched. Vertical velocity is left entirely to gravity and jumping, which is what separates this from the top-down movement in the base template. Setting y here would fight gravity and break jumps.

Sprinting multiplies the target speed by `SPRINT_MULTIPLIER` while Shift is held. It doesn't apply an impulse of its own, it just raises the ceiling that walking accelerates toward.

### Air Control

The `control` multiplier scales how much of the velocity gap is closed each frame:

```java
float control = isGrounded ? 1f : AIR_CONTROL;
```

On the ground it's full, so movement feels responsive. In the air it drops to 10%, so the player can steer slightly but can't instantly change direction. This matters most when landing from a grapple swing at high speed, where full air control would snap the player back to walking pace the moment a direction key was pressed.

### Jumping

On main, a ground jump emits `jumpStart` and queues a single upward impulse of 27 after a 90 ms animation-anticipation delay. An ordinary airborne jump is rejected.

`isGrounded` is cleared immediately so a single press can't be double-counted before the next physics step updates the raycast.

Jumping while attached to a grapple releases the rope instead, adding a smaller upward kick on top of the existing swing velocity.

### Ground Detection

A short ray is cast downward from the player's feet each frame:

```java
Vector2 position = entity.getCenterPosition();
float halfHeight = entity.getScale().y / 2f;
Vector2 rayStart = position.cpy().sub(0, halfHeight);
Vector2 rayEnd = rayStart.cpy().sub(0, 0.15f);
```

Two details matter here. The ray starts at the feet rather than the centre, otherwise it never leaves the player's own collider and always reports false. And it filters on `PhysicsLayer.SOLID`, so the player can jump off any solid terrain rather than only the ground layer.

### Pausing

`PlayerActions` tracks pause state through `togglePaused`. A walking request received while paused calls `stopWalking()` rather than accepting movement. Simulation pausing also involves the wider physics/entity services; this handler alone does not establish whether physics continues. Death disables player input, stops horizontal walking and clears any queued jump.

### Sprint 2 Additions — PR #145, Not Yet Merged

#### Dash and sprint

Shift attempts a horizontal dash in the movement direction, falling back to the last facing direction. The burst uses velocity 14 for 0.15 seconds, temporarily disables gravity and holds vertical velocity at zero. On completion it restores gravity and applies a 0.1-second recovery with control multiplier 0.2. Hurt interrupts the dash.

Dash attempts reject active dash, cooldown, pause, grapple attachment and an already-used airborne allowance. The nominal cooldown is 1 second, but landing and ground/grapple jumps reset cooldown and air-dash allowance. Sprint release has a 0.12-second grace period; repressing Shift cancels the pending stop. Distinct dash events currently both select `air_dash`; see [Animations](Animations).

#### Jump and grapple changes

The pending ground-jump path changes `JUMP_FORCE` to 22, applies an immediate impulse of 22 and queues another 22 after 90 ms. This is the current source behaviour, not a verified single-impulse design or a manually reproduced defect. Space while attached releases with an upward impulse of `22 × 0.7 = 15.4`.

The newer `594edee` commit adds W/S rope climbing/descent, alongside rope wrapping and persistent bends. These are no longer just planned work, but remain unmerged. See [Player Grappling](Player-Grappling) for the rope-length limits and implementation.

### Events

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
| `JUMP_FORCE` | 27 on main | Ground-jump impulse, queued after 90 ms |
| `AIR_CONTROL` | 0.1 | Fraction of steering available mid air |
| `ROPE_JUMP_MULTIPLIER` | 0.7 | Scales the jump when leaving a grapple |

## Testing

Automated tests cover:

- Walk events firing with the correct direction for A, D and the arrow keys
- Walk stopping when keys are released
- Jump firing on Space
- Sprint and sprint stop firing on Shift press and release

Relevant test classes: `KeyboardPlayerInputComponentTest` and `PlayerActionsTest`.

`PlayerActionsTest` covers selected death and queued-jump cases; it does not establish movement speed, dash recovery or ground-jump impulse count. Box2D-based tests are possible and are used by the grapple tests. Verify movement feel, grounding and dash/jump interactions in the desktop game. Dhiren reported movement/sprint/jump working on the original regression branch `70545fc`; that playtest predates PR #145's newer mechanics.

## Known Limitations

If the game window loses focus while a movement key is held, `keyUp` never fires and the key stays registered as held, so the player keeps walking until it's pressed and released again.

There is no coyote time or jump buffering, so jumps must be timed precisely at the edge of a platform.

Walking is horizontal. Ladders and crouching are not implemented in the reviewed path. PR #145 adds vertical traversal by changing attached rope length, not by converting walking to free vertical movement. Its integrated dash, jump and new climbing behaviour have not been manually verified in this documentation review.

## Relevant Development Links

- [Player Movement #27](https://github.com/UQcsse3200/2026-studio-2/issues/27)
- [Pending movement/source implementation](https://github.com/UQcsse3200/2026-studio-2/blob/594edee4b70338f7754bb469b87a416310fe02cc/source/core/src/main/com/csse3200/game/components/player/PlayerActions.java)

## Contribution Attribution

Player movement, sprinting, jumping, ground detection and air control were implemented by Darcy Franklin (DarcyMF).

Later work includes Tristan Sheedy's jump/animation/sizing integration, Rohan Shirkhedkar's SOLID-layer and rope-climbing work, and Josiah Enns's dash-animation integration. Pending dash mechanics and recovery commits are authored as `abhatia1be24-bit`. Aryan Bhatia's confirmed account is [AryanBhatia006](https://github.com/AryanBhatia006); this documentation does not assume those two handles are equivalent.
