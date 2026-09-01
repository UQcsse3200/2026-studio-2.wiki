# Player Attack System

## Introduction

The Player Attack System provides mouse-aimed ranged combat while separating player input from weapon-specific behaviour. This design allows additional attack types, such as melee weapons, to be introduced without rewriting the input system.

The Sprint 1 implementation provides an unlimited-ammunition bow attack using physical arrow projectiles.

## Controls

| Input       | Action                                |
| ----------- | ------------------------------------- |
| `E`         | Fire an arrow toward the mouse cursor |
| Release `E` | Allows another arrow to be fired      |

Only one arrow is fired per key press, preventing repeated attacks while the key is held.

## Architecture
```mermaid
flowchart LR
    Input[Keyboard Input] -->|primaryAttack direction| Coordinator[PlayerAttackComponent]
    Coordinator --> Behaviour[AttackBehaviour]
    Behaviour --> Bow[BowComponent]
    Bow --> Factory[ProjectileFactory]
    Factory --> Arrow[ArrowProjectileComponent]
    Arrow -->|takeDamage event| NPC[Enemy CombatStatsComponent]
```

### `KeyboardPlayerInputComponent`

Converts the mouse cursor from screen coordinates into a world-space direction using the active camera. It then triggers:
```java
entity.getEvents().trigger("primaryAttack", aimDirection);
```

The input component does not know which weapon is equipped.

### `PlayerAttackComponent`

Acts as the attack coordinator. It listens for `primaryAttack` and delegates the request to the currently active `AttackBehaviour`.

The active behaviour can be changed using:
```java
playerAttackComponent.setActiveAttack(newAttackBehaviour);
```

### `AttackBehaviour`

Defines the common interface used by player attack types:
```java
public interface AttackBehaviour {
  void attack(Vector2 direction);
}
```

This allows bow, melee, magic, or other attacks to share the same input and coordinator.

### `BowComponent`

Implements `AttackBehaviour` and owns bow-specific behaviour:

- Normalises the aiming direction.
- Calculates the arrow’s spawn position.
- Creates the arrow through `ProjectileFactory`.
- Registers the projectile with `EntityService`.
- Plays the attack sound.
- Triggers `attackAnimation` for animation integration.

### `ProjectileFactory`

Creates a standard player arrow with:

| Property      | Value                     |
| ------------- | ------------------------- |
| Damage        | 10                        |
| Speed         | 15 world units per second |
| Maximum range | 15 world units            |
| Physics layer | `PLAYER_PROJECTILE`       |

Standard arrows currently use unlimited ammunition.

## Projectile Lifecycle

`ArrowProjectileComponent` controls arrow movement and collision behaviour.

1. The arrow receives its initial velocity.
2. A small gravity scale gives it slight vertical drop.
3. Continuous collision detection prevents it passing through targets.
4. On NPC collision, the arrow triggers the target’s `takeDamage` event.
5. On NPC, ground, or obstacle collision, the arrow becomes spent.
6. The arrow is safely removed through `EntityService.scheduleRemoval()`.
7. Arrows are also removed after exceeding their maximum range.

Enemy death and removal are handled separately from the attack system. The current attack implementation applies damage but does not directly own the enemy lifecycle.

## Adding Another Attack Type

A future melee implementation can implement the same interface:
```java
public class MeleeComponent extends Component implements AttackBehaviour {
  @Override
  public void attack(Vector2 direction) {
    // Perform melee attack
  }
}
```

It can then become active without changing keyboard input:
```java
playerAttackComponent.setActiveAttack(meleeComponent);
```

## Testing

Automated tests cover:

- Mouse-to-world attack aiming.
- One attack per `E` press.
- Missing-camera handling.
- Delegation to the active `AttackBehaviour`.
- Switching attack behaviours.
- Bow projectile spawning and direction normalisation.
- Attack sound and animation events.
- Projectile velocity, gravity, and continuous collision.
- NPC damage through the `takeDamage` event.
- One-hit behaviour.
- Ground and obstacle collision.
- Maximum-range expiry.
- Safe deferred entity removal.

Relevant test classes:

- `KeyboardPlayerInputComponentTest`
- `PlayerAttackComponentTest`
- `BowComponentTest`
- `ArrowProjectileComponentTest`
- `EntityServiceTest`

## Known Limitations

- Standard arrows currently have unlimited ammunition.
- Inventory and Team 2 arrow-item integration remain future work.
- The arrow uses a programmatically rendered shaft rather than final artwork.
- Enemy death/removal is outside the current attack component.
- Final attack animations are connected through an event but require finished assets.

## Relevant Development Links

- [Player Attack ticket #31](https://github.com/UQcsse3200/2026-studio-2/issues/31)
- [Combined Player PR #57](https://github.com/UQcsse3200/2026-studio-2/pull/57)
- [Initial ranged attack implementation](https://github.com/UQcsse3200/2026-studio-2/commit/da6ecb86f27b45f35163c830f193335718f063d9)
- [Attack abstraction refactor](https://github.com/UQcsse3200/2026-studio-2/commit/7b4c741a9389bac113c568a3aba3b661490754ba)

## Contribution Attribution

The ranged-attack implementation, automated tests, attack abstraction, and initial player-system integration were completed by Dhiren Malik (`deerainn`). Movement and grapple functionality were implemented by Darcy Franklin, while later integration changes to camera handling, physics, and damage events were completed by Rohan Shirkhedkar
