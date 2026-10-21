
# Calypso

[← Back to Enemies](Enemies)

## Overview

Calypso is a boss enemy encountered in the boss level. It is created through `EnemyFactory.createCalypso()` and spawned by `LevelBossGameArea.java`.

Calypso uses multiple combat behaviours, including a melee sweep attack, timed attacks, and teleportation.

## Implementation

### `CalypsoConfig.java`

`CalypsoConfig` extends `EnemyConfig`, allowing Calypso to use the standard enemy configuration fields.

```java
public class CalypsoConfig extends EnemyConfig {}
```

### `EnemyFactory.java`

The `createCalypso()` method is responsible for creating and configuring the boss entity.

```java
public static Entity createCalypso(
    Entity target, List<Vector2> tpPositions, CameraComponent camera) {
  EnemyConfig config = configs.calypso;
  Entity calypso = createEnemy(target, config);
  // Additional animation, component and attack setup
  return calypso;
}
```

The method initially creates Calypso using the shared `createEnemy()` functionality, then adds boss-specific components and attack tasks.

## Animations

Calypso uses an animation atlas located at `images/enemies/calypso.atlas`.

Three animations are registered:

| Animation | Behaviour |
|---|---|
| `idle` | Looping idle animation |
| `walk` | Looping movement animation |
| `sweep` | Non-looping melee sweep animation |

The sweep animation uses a calculated wind-up time to coordinate the attack timing with its animation frames.

## Boss Components

The following components are added during Calypso's creation:

| Component | Purpose |
|---|---|
| `EnemyAnimationController` | Controls enemy animation behaviour |
| `AnimationRenderComponent` | Renders the boss animations |
| `EnemyTeleportComponent` | Provides teleportation behaviour |
| `BossHealthRenderComponent` | Renders the boss health bar |

The factory also scales Calypso's sprite and configures its physics collider.

## Combat Behaviour

### Sweep Attack

Calypso uses `SweepAttackTask` for a telegraphed melee attack.

```java
new SweepAttackTask(
    target,
    CALYPSO_SWEEP_PRIORITY,
    sweepRange,
    CALYPSO_SWEEP_HEIGHT,
    sweepWindUp,
    CALYPSO_SWEEP_DURATION,
    CALYPSO_SWEEP_COOLDOWN)
```

The sweep attack uses a configurable range, height, wind-up duration, attack duration and cooldown.

The factory comments indicate that the sweep triggers `attackStart` and `hitPlayer` events.

### Timed Attack

Calypso also registers a `TimerAttackTask`:

```java
new TimerAttackTask(target, 25, 100, 0, 1, 0, 15)
```

The exact meaning of these parameters and the attack behaviour will be documented after reviewing `TimerAttackTask.java`.

## Teleportation

Calypso receives an `EnemyTeleportComponent`:

```java
new EnemyTeleportComponent(tpPositions, 500L, 10000L)
```

The component receives a list of teleport positions and two timing parameters.

The precise teleportation conditions and timing behaviour will be documented after reviewing the component implementation.

## Boss Health Bar

Calypso uses `BossHealthRenderComponent` to display its boss health bar.

```java
calypso.addComponent(new BossHealthRenderComponent(camera));
```

## Combat Phases

The phase-transition behaviour is still to be verified from the implementation.

## Testing

Test coverage will be documented after reviewing the relevant test classes.

## Related Issues

- [#269 — Calypso Boss Phases](https://github.com/UQcsse3200/2026-studio-2/issues/269)
- [#257 — Boss Health Bar](https://github.com/UQcsse3200/2026-studio-2/issues/257)
