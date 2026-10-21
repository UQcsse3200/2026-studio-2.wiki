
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

### `SummonTaskTest.java`

The `SummonTaskTest.java` class contains JUnit 5 unit tests for the Necromancer's Skeleton Warrior summoning behaviour.

The tests use Mockito to simulate game services and verify that Skeleton Warriors are spawned at the expected positions without overlapping consecutive summons.

The test class uses `@ExtendWith(GameExtension.class)` to provide the game testing environment.

### Test Environment Setup

The `@BeforeEach` method prepares the services required by the summoning system.

These include:
- `GameTime` — Mocked to control the time between summons.
- `PhysicsService` — Registered for physics-related functionality.
- `EntityService` — Tracks entities created during the tests.
- `RenderService` — Mocked to support rendering dependencies.
- `LightingService` — Mocked to support lighting dependencies.
- `ResourceService` — Mocked to provide textures and texture atlases.

The services are registered through `ServiceLocator`.

```java
@BeforeEach
void setUp() {
  gameTime = mock(GameTime.class);
  ServiceLocator.registerTimeSource(gameTime);
  ServiceLocator.registerPhysicsService(new PhysicsService());
  ServiceLocator.registerEntityService(new EntityService());
}
```

The remaining setup mocks rendering, lighting, and resource dependencies so the tests can create Skeleton Warrior entities without requiring normal gameplay rendering.

### Test 1 — Summoning at the Expected Position

**Method:** `shouldSummonSkeletonAtExpectedPosition()`

This test verifies that the Necromancer creates a Skeleton Warrior at the expected spawn position.

The test:
1. Creates a player at `(3, 2)`.
2. Creates a Necromancer at `(2, 2)`.
3. Attaches `SummonTask` to the Necromancer.
4. Simulates the game time reaching 6000 milliseconds.
5. Calls `summonTask.update()`.
6. Verifies that a Skeleton Warrior was created at `(3, 2)`.

```java
assertNotNull(summoned[0], "Necromancer should summon a Skeleton Warrior");
assertEquals(3f, summoned[0].getPosition().x, 0.001f);
assertEquals(2f, summoned[0].getPosition().y, 0.001f);
```

The assertions verify that the summon event produces an entity and that its position matches the first available spawn offset.

### Test 2 — Preventing Overlapping Summons

**Method:** `shouldNotSpawnTwoSkeletonsAtSamePosition()`

This regression test was introduced to address an issue where multiple Skeleton Warriors could spawn at overlapping positions.

The test simulates three consecutive summons at different game times:

| Summon | Simulated Time |
|---|---|
| First | 6000 ms |
| Second | 12000 ms |
| Third | 18000 ms |

```java
when(gameTime.getTime()).thenReturn(6000L);
summonTask.update();

when(gameTime.getTime()).thenReturn(12000L);
summonTask.update();

when(gameTime.getTime()).thenReturn(18000L);
summonTask.update();
```

Each spawned Skeleton Warrior is added to a list and registered with `EntityService`, allowing subsequent summons to detect previously spawned enemies.

```java
necromancer
    .getEvents()
    .addListener(
        "spawnEntity",
        (Entity spawned) -> {
          summoned.add(spawned);
          ServiceLocator.getEntityService().register(spawned);
        });
```

After the three summons, the test verifies that exactly three Skeleton Warriors were created.

```java
assertEquals(3, summoned.size(), "Expected three summoned Skeleton Warriors");
```

It then checks that consecutive summons do not occupy the same position.

```java
assertFalse(
    summoned.get(0).getPosition().epsilonEquals(
        summoned.get(1).getPosition(), 0.001f),
    "Skeleton Warriors should not spawn at the same position");

assertFalse(
    summoned.get(1).getPosition().epsilonEquals(
        summoned.get(2).getPosition(), 0.001f),
    "Third Skeleton Warrior should not overlap the second");
```

`epsilonEquals()` compares two positions using a tolerance of `0.001f` to account for floating-point precision.

These assertions verify that the first and second summons have different positions, and that the second and third summons have different positions.

### Mocking Rendering Dependencies

The tests use Mockito's `mockConstruction()` to mock components that would otherwise require additional rendering or lighting setup.

```java
try (var lights = mockConstruction(PointLightComponent.class);
    var particles = mockConstruction(ParticleEffectsRenderingComponent.class)) {
  summonTask.update();
}
```

This allows the tests to focus on summoning behaviour without depending on the normal construction of lighting and particle effect components.

### Running the Tests

From the `source` directory, run:

```bash
./gradlew :core:test
```

To check Java formatting:

```bash
./gradlew spotlessJavaCheck
```

Both commands completed successfully after the Necromancer changes were integrated with the latest `Enemy-Sprint-4` branch.

### Related Issue

[#284 — Necromancer Summoning Overlap](https://github.com/UQcsse3200/2026-studio-2/issues/284)

## Related Issues

- [#284 — Necromancer Summoning Overlap](https://github.com/UQcsse3200/2026-studio-2/issues/284)
