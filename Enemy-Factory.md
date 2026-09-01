# Overview
EnemyFactory creates enemy entities for the game. It loads stats and behaviour from configs/Enemies.json and spawns configured entities into the game area. All enemy types share a common base, with specific methods for each type with different sprites and attack behaviour.

## Source
source/core/src/main/com/csse3200/game/entities/factories/EnemyFactory.java

# Enemy Types
Skeleton warrior
 - Method: createSkeletonWarrior
 - Entity with a melee with wind-up delay
Skeleton archer
 - Method: createSkeletonArcher
 - Entity with ranged projectile

# Adding a new enemy type
1. Add a config block to configs/Enemies.json
2. Add a matching field to EnemyConfigs
3. Add the sprite to source/core/assets/images
4. Add a createX(Entity target) method to EnemyFactory following the current pattern: call createEnemy, add a TextureRenderComponent, call scaleEntity(), and add any specific type of attack.
5. Register the new texture in the game area's texture list