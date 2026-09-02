# Overview
`DelayedAttackTask()` allows an enemy to perform melee attacks on a specified target. It is performed whenever the target is within the given attack range, so long as no other tasks have a higher priority. The enemy will then wait until the cooldown is finished before attempting to attack the target. The attack is only successful if the target is still within the attack range after the cooldown is finished.

# Usage
`DelayedAttackTask()` should be called inside of [`EnemyFactory.java`](Enemy-Factory) for each enemy that has a melee attack.

The method takes four parameters:
|Parameter|Description|
|---|---|
|`target`|The entity to attack (player)|
|`priority`|The priority of the task|
|`attackRange`|The maximum range at which the attack can be performed|
|`attackCooldown`|The time between beginning the attack and hitting the `target`|

When the task is called, the enemy will do nothing until the `attackCooldown` is finished, at which point it uses `Vector2.dst()` to determine whether the `target` is still in range. If the distance is less than the `attackRange`, the `target` will be hit for the amount of damage specified by the enemies `CombatStatsComponent`.