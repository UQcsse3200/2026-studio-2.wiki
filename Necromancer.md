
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

The Necromancer uses `SummonTask.java` to summon Skeleton Warriors when the player is within the configured attack range.

The summoning logic checks eight surrounding positions to avoid spawning Skeleton Warriors on top of nearby enemies.

We will document the implementation, cooldown, priority and spawn position validation in detail here.

## Testing

The Necromancer summoning behaviour is tested using `SummonTaskTest.java`.

The regression tests verify that three consecutive summons do not overlap.

## Known Limitations

The summoning position check considers nearby enemies but does not fully validate walls or terrain obstacles.

## Related Issues

- [#284 — Necromancer Summoning Overlap](https://github.com/UQcsse3200/2026-studio-2/issues/284)
