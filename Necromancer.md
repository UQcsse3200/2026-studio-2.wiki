
# Necromancer

## Overview

The Necromancer is an enemy that performs ranged attacks and summons Skeleton Warriors during combat.

Its summoning ability introduces additional enemies into the fight, requiring the player to manage multiple threats.

## Behaviour and AI

The Necromancer uses AI tasks to control its combat behaviour, including ranged attacks and Skeleton Warrior summoning.

## Ranged Projectile Attack

The Necromancer uses the enemy projectile system to fire projectiles towards the player.

This behaviour involves:
- `RangedAttackTask.java`
- `ProjectileFact.java`
- `ProjectileComponent.java`

## Skeleton Summoning


## Skeleton Summoning

The Necromancer uses `SummonTask.java` to summon Skeleton Warriors during combat. The class extends `DefaultTask` and implements `PriorityTask`, allowing it to participate in the enemy AI task system.

The summoning process consists of three main stages:
1. Checking the target's distance and the summoning cooldown.
2. Finding an available spawn position around the Necromancer.
3. Creating and spawning a Skeleton Warrior.

### Task Priority and Cooldown

The `getPriority()` method checks whether the target is within `attackRange` and whether enough time has passed since the previous summon.

```java
@Override
public int getPriority() {
  float distance = owner.getEntity().getPosition().dst(target.getPosition());

  long currentTime = ServiceLocator.getTimeSource().getTime();
  boolean canSummon = currentTime - lastSummonTime >= cooldown * 1000;

  if (canSummon && distance <= attackRange) {
    return priority;
  }

  return -1;
}
```

When both conditions are satisfied, the task returns its configured priority. Otherwise, it returns `-1`.

The `update()` method performs the summon once the cooldown has elapsed:

```java
@Override
public void update() {
  long currentTime = ServiceLocator.getTimeSource().getTime();

  if (currentTime - lastSummonTime >= cooldown * 1000) {
    summonSkeleton();
    lastSummonTime = currentTime;
  }
}
```

The cooldown is measured in seconds and converted to milliseconds using `cooldown * 1000`.

### Spawn Position Selection

To prevent Skeleton Warriors from spawning on top of each other, `summonSkeleton()` checks eight candidate positions around the Necromancer.

```java
float[][] offsets = {
  {1f, 0f},   // Right
  {-1f, 0f},  // Left
  {0f, 1f},   // Above
  {0f, -1f},  // Below
  {1f, 1f},  // Top-right
  {-1f, 1f}, // Top-left
  {1f, -1f}, // Bottom-right
  {-1f, -1f} // Bottom-left
};
```

Each offset is added to the Necromancer's position. The first position that is not occupied by a nearby enemy is selected.

### Creating the Skeleton Warrior

```java
for (float[] offset : offsets) {
  float spawnX = x + offset[0];
  float spawnY = y + offset[1];

  if (!isSpawnPositionOccupied(spawnX, spawnY)) {
    Entity skeletonWarrior = EnemyFactory.createSkeletonWarrior(target);
    skeletonWarrior.setPosition(spawnX, spawnY);

    necromancer.getEvents().trigger("spawnEntity", skeletonWarrior);
    return;
  }
}
```

`EnemyFactory.createSkeletonWarrior(target)` creates the Skeleton Warrior entity, while `setPosition()` assigns its spawn location.

The `spawnEntity` event requests that the entity be spawned in the game.

If all eight positions are occupied, the summon is skipped.

### Spawn Occupancy Detection

The `isSpawnPositionOccupied()` method checks registered entities to determine whether a candidate spawn position is already occupied.

```java
private boolean isSpawnPositionOccupied(float x, float y) {
  for (Entity other : ServiceLocator.getEntityService().getEntities()) {
    if (other == owner.getEntity()) {
      continue;
    }

    if (other.getComponent(
        com.csse3200.game.components.npc.EnemyAnimationController.class) == null) {
      continue;
    }

    float distance = other.getPosition().dst(x, y);

    if (distance < 1.0f) {
      return true;
    }
  }

  return false;
}
```

The method ignores the Necromancer itself and entities without `EnemyAnimationController`.

A candidate position is considered occupied if another relevant enemy is less than `1.0f` units away.

This prevents overlapping enemy summons while keeping the spawning logic straightforward.


## Testing

The Necromancer summoning behaviour is tested using `SummonTaskTest.java`.

The regression tests verify that three consecutive summons do not overlap.

## Known Limitations

The summoning position check considers nearby enemies but does not fully validate walls or terrain obstacles.

## Related Issues

- [#284 — Necromancer Summoning Overlap](https://github.com/UQcsse3200/2026-studio-2/issues/284)
