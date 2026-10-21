
# Description

Enemies are hostile NPCs that the player encounters during each level. They can damage the player through melee, ranged, or contact-based attacks.

The `EnemyFactory` class is responsible for creating enemy entities, while enemy statistics and behaviour settings are configured through the enemy configuration system.

# Enemy Types

The game contains several enemy types with different combat behaviours and attack patterns.

| Enemy | Sprite | Description |
|---|:---:|---|
| [Skeleton Warrior](https://github.com/UQcsse3200/2026-studio-2/wiki/Skeleton-Warrior) | <img src="https://github.com/user-attachments/assets/0d7529bd-c8a2-44f3-b498-a7e7e96e6db9" width="90" alt="Skeleton Warrior" /> | A melee enemy that attacks the player at close range. |
| [Skeleton Archer](https://github.com/UQcsse3200/2026-studio-2/wiki/Skeleton-Archer) | <img src="https://github.com/user-attachments/assets/2730c1af-b4e7-4b8f-b6a2-f31d4e7b9053" width="90" alt="Skeleton Archer" /> | A ranged enemy that fires projectiles at the player. |
| [Vulture](https://github.com/UQcsse3200/2026-studio-2/wiki/Vulture) | <img src="https://github.com/user-attachments/assets/dce32b98-811e-473f-bafa-a70a405f7dd7" width="90" alt="Vulture" /> | A flying enemy that performs contact attacks, applies knockback, and retreats after hitting the player. |
| [Necromancer](https://github.com/UQcsse3200/2026-studio-2/wiki/Necromancer) | <img src="https://github.com/user-attachments/assets/a3ab977b-f901-4136-9e60-807a6986df1b" width="90" alt="Necromancer" /> | An enemy that performs ranged attacks and summons Skeleton Warriors. See the dedicated page for implementation details, summoning behaviour, and testing. |
| [Calypso](https://github.com/UQcsse3200/2026-studio-2/wiki/Calypso) | <img src="https://github.com/user-attachments/assets/bad53054-aaeb-43d6-9d0c-02fdf5e33c58" width="90" alt="Calypso" /> | A boss enemy with melee sweep attacks, timed attacks, teleportation, and a dedicated health bar. |

# Components

## `EnemyFactory.java`

The main class responsible for creating enemy entities.

It initialises shared components such as physics, combat statistics, collision handling, health rendering, and AI tasks.

Specific factory methods configure individual enemy types and their animations.

See [Enemy Factory](https://github.com/UQcsse3200/2026-studio-2/wiki/Enemy-Factory) for implementation details, usage examples, and supported enemy types.

## `EnemiesConfig` and `EnemyConfig`

`EnemiesConfig` contains configurations for the different enemy types currently implemented in the game.

`EnemyConfig` defines the values used to customise individual enemies, including health, attack damage, movement speed, detection range, and AI behaviour.

Enemy configuration values are stored in `core/assets/configs/Enemies.json`.

## `ProjectileComponent`

Handles projectile behaviour after creation, including movement and interactions with other entities.

## `ProjectileFactory.java`

Factory responsible for creating projectile entities used by ranged attacks.

## `RangedAttackTask`

Allows enemies to perform ranged attacks by firing projectiles at the player.

## `DelayAttackTask.java`

Allows an enemy to perform a melee attack with a given delay.

See [Enemy Delayed Attack](https://github.com/UQcsse3200/2026-studio-2/wiki/Enemy-Delayed-Attack).

## `EnemyDeathComponent.java`

Handles enemy death when HP reaches 0.

Uses a listener on `CombatStatsComponent.setHealth()` to call `scheduleForDisposal()` when health is set to 0.

## `EnemyItemDropComponent.java`

Handles item dropping at arbitrary health values.

Specific health-item drops can be customised as a list within the `Enemies.json` configuration file.

Uses a listener on `CombatStatsComponent.setHealth()` to loop through the health-item drops, check whether any health thresholds have been crossed, and create and register items as necessary.

## `EnemyHealthRenderComponent.java`

Renders a health bar for a given enemy.

Uses a listener on `CombatStatsComponent.setHealth()` to update a `Pixmap` / `SpriteBatch` illustration of a thin, flat bar filled proportionately to the enemy's remaining health.

## `SummonTask.java`

Handles the Necromancer's Skeleton Warrior summoning behaviour.

Checks eight surrounding spawn positions and selects the first position that is not occupied by a nearby enemy.

If no suitable position is available, the summon is skipped to prevent overlapping enemies.

## `TouchAttackComponent.java`

Handles contact-based attacks when an enemy's hitbox collides with a valid target.

Applies damage using `CombatStatsComponent` and can apply knockback to the target.

The component also triggers the `hitPlayer` event after an attack against a target with combat statistics.

This event can activate repositioning behaviour, as used by the Vulture.

## `ChaseTask.java`

Controls enemy pursuit of the player based on detection distance and line of sight.

When chasing, the task updates the enemy's movement target to follow the player's current position.

Supports both ground-based and flying enemies. Flying enemies skip ground-edge detection.

## `RepositionTask.java`

Allows an enemy to retreat after hitting the player.

Listens for the `hitPlayer` event and calculates a movement destination away from the player.

Supports both ground and flying movement behaviour.

For flying enemies such as the Vulture, repositioning can occur in both horizontal and vertical directions.

## `WanderTask.java`

Provides wandering movement using the enemy's configured wander range and wait time.

The task is included in the shared enemy AI configuration for applicable enemy types.

## `EnemyTeleportComponent.java`
This is the teleport ability for Calypso. 

It takes in a hard-coded set of coordinates in a level and repositions her randomly to those coordinates.

## `BossPhaseComponent.java`
Component for changing Calypso's boss phase upon reaching <= Max HP. 

After phase change, Calypso will gain the TimerAttack and Summon abilities

# UML Diagram

The following UML class diagram illustrates the enemy system architecture, including enemy creation, entity components, and AI task management.

```mermaid
classDiagram
    direction TB

    class EnemyFactory {
        +createSkeletonWarrior(Entity) Entity
        +createSkeletonArcher(Entity) Entity
        +createVulture(Entity) Entity
        +createNecromancer(Entity) Entity
        +createCalypso(...) Entity
        +createEnemy(Entity, EnemyConfig) Entity
    }

    class EnemyConfig
    class EnemiesConfig

    class Entity {
        -int id
        -IntMap~Component~ components
        +getComponent(Class) Component
        +addComponent(Component) Entity
    }

    class Component {
        #Entity entity
        #boolean enabled
        +create() void
        +update() void
        +dispose() void
    }

    class CombatStatsComponent
    class TouchAttackComponent
    class PhysicsMovementComponent
    class EnemyDeathComponent
    class EnemyItemDropComponent
    class RenderComponent
    class EnemyHealthRenderComponent

    class MovementController {
        <<interface>>
    }

    class AITaskComponent {
        -List~PriorityTask~ priorityTasks
        -PriorityTask currentTask
        +addTask(PriorityTask) AITaskComponent
        +update() void
    }

    class TaskRunner {
        <<interface>>
    }

    class Task {
        <<interface>>
    }

    class PriorityTask {
        <<interface>>
        +getPriority() int
    }

    class DefaultTask {
        <<abstract>>
        #TaskRunner owner
        #Status status
        +start() void
        +update() void
        +stop() void
    }

    class ChaseTask
    class RangedAttackTask
    class RepositionTask
    class SummonTask
    class WanderTask

    EnemyFactory ..> EnemyConfig : uses
    EnemyFactory ..> EnemiesConfig : reads
    EnemyFactory ..> Entity : creates

    Entity "1" *-- "0..*" Component : contains

    Component <|-- CombatStatsComponent
    Component <|-- TouchAttackComponent
    Component <|-- PhysicsMovementComponent
    Component <|-- EnemyDeathComponent
    Component <|-- EnemyItemDropComponent
    Component <|-- RenderComponent
    RenderComponent <|-- EnemyHealthRenderComponent
    Component <|-- AITaskComponent

    MovementController <|.. PhysicsMovementComponent
    TaskRunner <|.. AITaskComponent

    AITaskComponent "1" o-- "0..*" PriorityTask : manages

    Task <|-- PriorityTask
    Task <|.. DefaultTask

    DefaultTask <|-- ChaseTask
    DefaultTask <|-- RangedAttackTask
    DefaultTask <|-- RepositionTask
    DefaultTask <|-- SummonTask
    DefaultTask <|-- WanderTask

    PriorityTask <|.. ChaseTask
    PriorityTask <|.. RangedAttackTask
    PriorityTask <|.. RepositionTask
    PriorityTask <|.. SummonTask
    PriorityTask <|.. WanderTask

    TouchAttackComponent ..> CombatStatsComponent : applies damage
    TouchAttackComponent ..> RepositionTask : hitPlayer event
```


# Testing

The enemy system includes unit tests for individual components and AI tasks, as well as visual testing of enemy behaviour.

## Existing Documented Tests

- `DelayedAttackTaskTest.java` — tests delayed attack behaviour.
- `EnemyDeathComponentTest.java` — tests enemy death handling.
- `SummonTaskTest.java` — tests Necromancer summoning behaviour, including the prevention of overlapping Skeleton Warrior summons.
- Visual testing — checks that enemies behave according to their configuration, including Skeleton Archer projectile attacks and enemies taking damage when attacked by the player.

The existing documentation reports verification using:

```bash
./gradlew :core:test
./gradlew spotlessJavaCheck
```

These commands are recorded as existing verification steps; they have not been rerun as part of this documentation update.

## Contact Attack Tests

`TouchAttackComponentTest.java` covers the shared contact attack component.

Relevant test cases verify:

- Contact attacks against valid targets.
- Ignoring targets on incorrect physics layers.
- Safe handling of targets without combat statistics.
- Attack timing during continuous contact.
- Repeated `hitPlayer` events.
- Stopping attacks when contact ends.
- Correct ownership of hit events.
- Horizontal and vertical knockback.
- Knockback force scaling.

These tests are relevant to the Vulture's contact attack behaviour.

## Repositioning Tests

`RepositionTaskTest.java` verifies shared repositioning behaviour for ground enemies.

Relevant test cases cover:

- Repositioning activation after the `hitPlayer` event.
- AI task priority while repositioning.
- Moving away from the player.
- Completing repositioning after reaching the destination.
- Stopping at ledges.
- Stopping movement when the task is cancelled.

The Vulture uses the flying branch of `RepositionTask`, but these particular tests focus on ground behaviour.

## Chase Behaviour Tests

`ChaseTaskBehaviourTest.java` verifies ground-based chasing behaviour.

Relevant tests cover:

- Stopping at platform edges.
- Chasing across solid ground.
- Resuming movement when the player changes direction.

Flying enemies such as the Vulture use a different branch of the chase implementation, which skips ground-edge detection.

## EnemyItemDropComponentTest
'EnemyItemDropComponentTest.java' verifies whether entities will drop items upon death

Relevant tests cover:
- Dropping items upon dropping to 0 HP
- Dropping items at a position 
- Should not drop items when HP is not 0

## EnemyTeleportComponentTest
'EnemyTeleportComponentTest.java' verifies Calypso's teleportation ability

Relevant tests cover:
- Should wait until cooldown ends before teleporting
- Should teleport after hitting the player
- Should teleport periodically

## PoisonStatsComponentTest
'PoisonStatsComponentTest.java' verifies that the enemy takes damage over time when poisoned.

Relevant tests cover:
- Enemy shouldn't be poisoned to begin with
- Should not mistake poison for fire

## ProjectileAttackComponentTest
'ProjectileAttackComponentTest.java' verifies that entities take damage upon getting hit by projectile

Relevant test covers:
- Projectile should hurt target upon making contact with hit box
- Should ignore contact with its own hitbox

## AbstractChaseTaskTest
'AbstractChaseTaskTest.java' verifies chasing behaviour that's flying and on ground

Relevant Test Covers:
- Should notice player within view distance
- Should ignore player if it can't see

## EdgeDetectTaskTest
'EdgeDetectTaskTest.java' verifies the edge detection for entities

Relevant tests cover:
- Should find ground ahead if there's floor
- Should not find ground when there is none

## MovementTaskBehvaiourTest
'MovementTaskBehaviourTest.java' verifies how a movement task finishes, processes and ends

Relevant tests cover:
- Should fail if stuck for half a second
- Should not count as stuck while moving

## RangedAttackTaskBehvaiourTest
'RangedAttackTaskBehaviourTest.java' verifies whether an enemy shoots, how often they shoot, and where the shot starts

Relevant Tests Cover:
- Should shoot when cooldown ends
- Should not shoot at player out of range
- Should be on cool down after each shot

## SweepAttackTaskTest
'SweepAttackTaskTest.java' verifies that the enemy correctly performs sweep attacks

Relevant Tests Cover:
- Should sweep player in front of enemy
- Should not sweep at player beyond range
- Should ignore player that's above or below

## WanderTaskBehaviourTest
'WanderTaskBehaviourTest.java' verifies the wander behaviour for non-flying enemies

Relevant Tests Cover:
- Should carry on wandering if there is floor ahead
- Should stop at a ledge

## Testing Limitations

The inspected unit tests verify shared components and specific ground-based AI behaviours.

They do not, by themselves, establish complete integration-test coverage of every enemy type.

Additional tests could cover flying chase and repositioning behaviour, as well as complete enemy attack sequences.
