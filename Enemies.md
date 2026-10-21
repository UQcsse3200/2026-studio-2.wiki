# Description
Enemies are hostile NPCs the player will encounter during each level. These enemies will deal damage to the player through either melee or ranged attacks. It uses an EnemyFactory class to create each enemy type, and enemies' stats are modified through the config value.

# Enemy Types

The game contains several enemy types with different combat behaviours and attack patterns.



| Enemy | Sprite | Description |
|---|:---:|---|
| [Skeleton Warrior](https://github.com/UQcsse3200/2026-studio-2/wiki/Skeleton-Warrior) | <img src="https://github.com/user-attachments/assets/0d7529bd-c8a2-44f3-b498-a7e7e96e6db9" width="90" alt="Skeleton Warrior" /> | A melee enemy that attacks the player at close range. |
| [Skeleton Archer](https://github.com/UQcsse3200/2026-studio-2/wiki/Skeleton-Archer) | <img src="https://github.com/user-attachments/assets/2730c1af-b4e7-4b8f-b6a2-f31d4e7b9053" width="90" alt="Skeleton Archer" /> | A ranged enemy that fires projectiles at the player. |
| [Vulture](https://github.com/UQcsse3200/2026-studio-2/wiki/Vulture) | <img src="https://github.com/user-attachments/assets/dce32b98-811e-473f-bafa-a70a405f7dd7" width="90" alt="Vulture" /> | A flying enemy that performs contact attacks, applies knockback, and retreats after hitting the player. |
| [Necromancer](https://github.com/UQcsse3200/2026-studio-2/wiki/Necromancer) | <img src="https://github.com/user-attachments/assets/a3ab977b-f901-4136-9e60-807a6986df1b" width="90" alt="Necromancer" /> | An enemy that performs ranged attacks and summons Skeleton Warriors. See the dedicated page for implementation details, summoning behaviour, and testing. |
| [Calypso](https://github.com/UQcsse3200/2026-studio-2/wiki/Calypso) | <img src="https://github.com/user-attachments/assets/bad53054-aaeb-43d6-9d0c-02fdf5e33c58" width="90" alt="Calypso" /> | A boss enemy with melee sweep attacks, timed attacks, teleportation, and a dedicated health bar. |


# Components:
## `EnemyFactory.java`
The main class responsible for creating enemies

## `EnemiesConfig and EnemyConfig`
EnemiesConfig contains config for all enemy types currently in the game, and EnemyConfig contain base values to modify an enemy's behaviour

## `ProjectileComponent`
Handles projectile behaviour after creation, including its movement and interactions with other entities.

## `ProjectileFact.java`
Projectile Factory for an enemy's ranged attack

## `RangedAttackTask`
Allows the enemy to perform a ranged attack by firing a projectile at the player

## `DelayAttackTask.java`
Allows the enemy to perform a melee attack with a given delay \(See [Enemy Delayed Attack](../Enemy-Delayed-Attack)\)

## `EnemyDeathComponent.java`
Handles Enemy Death when HP reaches 0.

Uses a listener on CombatStatsComponent setHealth() to call scheduleForDisposal() when health is set to 0.

## `EnemyItemDropComponent.java`
Handles item dropping at arbitrary health. Specific health-item drops can be customised as a list within the `Enemies.json` config file.

Uses a listener on CombatStatsComponent setHealth() to loop through the health-item drops, checks if any health thresholds have been crossed, creates and registers items as necessary.

## `EnemyHealthRenderComponent.java`
Renders a health bar for a given enemy.

Uses a listener on CombatStatsComponent setHealth() to update a Pixmap / SpriteBatch illustration of a simple thin flat bar filled proportionately to the given health.

## `SummonTask.java`
Handles the Necromancer's Skeleton Warrior summoning behaviour.

Checks eight surrounding spawn positions and selects the first position that is not occupied by a nearby enemy. If no suitable position is available, the summon is skipped to prevent overlapping enemies.


### `TouchAttackComponent.java`

Handles contact-based attacks when an enemy's hitbox collides with a valid target.

Applies damage using `CombatStatsComponent` and can apply knockback to the target.

Also triggers the `hitPlayer` event, which can activate repositioning behaviour.

### `ChaseTask.java`

Controls enemy pursuit of the player based on detection distance and line of sight.

Supports both ground-based and flying enemies. Flying enemies skip ground-edge detection.

### `RepositionTask.java`

Allows an enemy to retreat after hitting the player.

Listens for the `hitPlayer` event and calculates a movement destination away from the player.

Supports both ground and flying movement behaviour.

### `WanderTask.java`

Provides wandering movement using the enemy's configured wander range and wait time.

### `EnemyItemDropComponent.java`

Handles item drops when an enemy dies, using the drop configuration assigned during enemy creation.

# UML Diagram
TBD

# Testing
* JUnit Test DelayedAttackTaskTest.java 
* JUnit Test EnemyDeathComponentTest.java
* Visual test to ensure that the enemy behaves as written in configs; archer enemy fires projectiles and takes damage when attacked by player
* JUnit Test SummonTaskTest.java — tests Necromancer summoning behaviour and verifies that three consecutive Skeleton Warrior summons do not overlap.
* Verified using ./gradlew :core:test and ./gradlew spotlessJavaCheck.




