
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


### Timed Attack — `TimerAttackTask.java`

Calypso uses `TimerAttackTask` to control an attack based on a time interval.

`TimerAttackTask` extends `DelayedAttackTask`, inheriting its attack functionality while overriding `getPriority()` to introduce an additional timing condition.

```java
public class TimerAttackTask extends DelayedAttackTask {
  private final float attackInterval;

  public TimerAttackTask(
      Entity target,
      int priority,
      float attackRange,
      float attackDelay,
      int attackDamage,
      float attackKnockback,
      float attackInterval) {
    super(target, priority, attackRange, attackDelay, attackDamage, attackKnockback);
    this.attackInterval = attackInterval;
  }
}
```

#### Attack Priority and Interval

The `getPriority()` method determines whether the timed attack is eligible to run.

```java
@Override
public int getPriority() {
  float distance = owner.getEntity().getCenterPosition().dst(target.getCenterPosition());
  long currentTime = ServiceLocator.getTimeSource().getTime();

  boolean cooldownComplete = currentTime > attackStartTime + attackInterval * 1000;

  if (isAttacking || (distance < attackRange && cooldownComplete)) {
    return priority;
  } else {
    return -1;
  }
}
```

The method checks:

1. The distance between Calypso and the target, using their centre positions.
2. Whether the configured attack interval has elapsed since `attackStartTime`.
3. Whether an attack is already in progress.

If the attack is already in progress, the task retains its priority. Otherwise, the target must be within range and the interval must have elapsed.

#### Calypso Configuration

`EnemyFactory.createCalypso()` registers the task using:

```java
.addTask(new TimerAttackTask(target, 25, 100, 0, 1, 0, 15));
```

This configures a priority of `25`, an attack range of `100` game units, zero attack delay, damage of `1`, zero knockback, and an attack interval of `15` seconds.

The actual attack execution is inherited from `DelayedAttackTask`.


#### Attack Execution — `DelayedAttackTask.java`

`TimerAttackTask` inherits its attack execution behaviour from `DelayedAttackTask`.

When the task starts, it records the current game time:

```java
@Override
public void start() {
  super.start();
  this.attackStartTime = ServiceLocator.getTimeSource().getTime();
}
```

The `update()` method controls when the attack is created and when the attacking state is reset.

```java
@Override
public void update() {
  long currentTime = ServiceLocator.getTimeSource().getTime();

  if (!isAttacking && currentTime >= attackStartTime + attackDelay * 1000) {
    createAttack();
    isAttacking = true;
  }

  if (isAttacking
      && currentTime >= attackStartTime + attackDelay * 1000 + attackDuration * 1000) {
    isAttacking = false;
    attackStartTime = currentTime;
  }
}
```

The attack is created after the configured delay. Once the attack duration has elapsed, the task resets `isAttacking` and updates `attackStartTime`.

#### Attack Entity Creation

The `createAttack()` method constructs a horizontal attack entity using `AttackFactory`.

```java
private void createAttack() {
  Vector2 size = new Vector2(attackRange, 1);

  Vector2 enemyPosition = owner.getEntity().getCenterPosition();
  float enemyWidth = owner.getEntity().getScale().x;
  float direction = target.getCenterPosition().sub(enemyPosition).x < 0 ? -1f : 1f;
  float offsetX = direction * (enemyWidth + size.x) / 2;

  Vector2 attackOffset = new Vector2(offsetX, 0);

  attack =
      AttackFactory.createNewAttack(
          size, attackOffset, attackDamage, 1f, attackKnockback, owner.getEntity());
  attack.setPosition(enemyPosition);
  ServiceLocator.getEntityService().register(attack);
}
```

The method:

1. Creates an attack area with width equal to `attackRange` and height `1`.
2. Determines whether the player is to the left or right of Calypso.
3. Calculates the horizontal offset for the attack.
4. Creates the attack entity with the configured damage and knockback.
5. Registers the attack entity with `EntityService`.

For Calypso, the timed attack uses:

| Property | Value |
|---|---|
| Priority | 25 |
| Attack range | 100 |
| Attack delay | 0 seconds |
| Attack damage | 1 |
| Knockback | 0 |
| Attack interval | 15 seconds |
| Attack duration | 1 second (inherited default) |

The attack interval affects AI task eligibility, while the parent class handles the actual attack creation and timing.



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
