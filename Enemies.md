# Description
Enemies are hostile NPCs the player will encounter during each level. These enemies will deal damage to the player through either melee or ranged attacks. It uses an EnemyFactory class to create each enemy type, and enemies' stats are modified through the config value.

# Components:
## `EnemyFactory.java`
The main class responsible for creating enemies

## `EnemiesConfig and EnemyConfig`
EnemiesConfig contains config for all enemy types currently in the game, and EnemyConfig contain base values to modify an enemy's behaviour

## `ProjectileComponent`
Component that creates the projectile

## `ProjectileFact.java`
Projectile Factory for an enemy's ranged attack

## `RangedAttackTask`
Allows the enemy to perform a ranged attack by firing a projectile at the player

## `DelayAttackTask.java`
Allows the enemy to perform a melee attack with a given delay \(See [Enemy Delayed Attack](../Enemy-Delayed-Attack)\)

## `EnemyDeathComponent.java`
Handles Enemy Death when HP reaches 0.
\n Uses a listener on CombatStatsComponent setHealth() to call scheduleForDisposal() when health is set to 0.

# UML Diagram
TBD

# Testing
* JUnit Test DelayedAttackTaskTest.java 
* JUnit Test EnemyDeathComponentTest.java
* Visual test to ensure that the enemy behaves as written in configs; archer enemy fires projectiles and takes damage when attacked by player






