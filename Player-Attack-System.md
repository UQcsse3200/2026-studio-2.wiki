# Player Attack System

## Introduction

The Player Attack System provides mouse-aimed bow and melee combat while separating input, inventory use, weapon coordination and weapon-specific behaviour.

The original Sprint 1 bow used unlimited ammunition. Main now integrates inventory-selected standard, fire and cold arrows, while rope arrows route to the grapple system without being consumed.

Reviewed 15 September 2026 against main `9fa2e67` and open [PR #145](https://github.com/UQcsse3200/2026-studio-2/pull/145) at `594edee`. Charged bow and the ammunition regression fixes below are in that PR, **not yet merged**.

## Controls

| Input       | Action                                |
| ----------- | ------------------------------------- |
| `E`         | Use the selected item; fire a combat arrow immediately |
| Release `E` | Allows another arrow to be fired      |
| Left click | Attempt melee toward the mouse cursor |
| Right click | Main: fire selected arrow; PR #145: charge combat arrow on press, fire on release |
| 1–9 or comma/period | Select an inventory slot / previous or next item |

Only one arrow is fired per key press, preventing repeated attacks while the key is held.

Slots are not fixed arrow-type bindings. Rope arrows remain immediate on right-click; hold it to stay grappled. Potions use E and are ignored by right-click shooting. See [Player Grappling](Player-Grappling) and [Player inventory](Player-inventory). The inventory page also describes newer inventory-branch work; its grid/API details should not be assumed to be merged into this player revision.

## Architecture

```mermaid
flowchart LR
    Input[Keyboard Input] --> ItemUse[ItemUseComponent]
    ItemUse -->|primaryAttack direction| Coordinator[WeaponComponent]
    Coordinator --> Behaviour[PrimaryWeapon / AttackBehaviour]
    Behaviour --> Bow[BowComponent]
    Bow --> Factory[ProjectileFactory]
    Factory --> Arrow[ArrowProjectileComponent]
    Arrow -->|takeDamage event| NPC[Enemy CombatStatsComponent]
```

### `KeyboardPlayerInputComponent`

Converts mouse coordinates into a world-space direction using the active camera. E calls `ItemUseComponent.useSelectedItem()` once per press; mouse buttons emit aimed `melee` or `shoot` events. Missing camera prevents aimed clicks; generic item use has a rightward fallback aim.

The input component does not know which weapon is equipped.

### `ItemUseComponent`

Routes the selected inventory item to bow, grapple or potion behaviour. A normal E arrow request selects the arrow type, emits `primaryAttack`, consumes one arrow and emits `itemUsed`. The pending readiness check rejects unavailable/busy primary weapons before spending ammunition.

### `WeaponComponent`

Replaces the earlier `PlayerAttackComponent`. It listens for `primaryAttack` and delegates to its equipped `PrimaryWeapon` when ready. `PrimaryWeapon` extends `AttackBehaviour` with `isReady()` and `getCooldownRemaining()`.

The active behaviour can be changed using:
```java
weaponComponent.setPrimaryWeapon(primaryWeapon);
```

### `AttackBehaviour`

Defines the common interface used by player attack types:
```java
public interface AttackBehaviour {
  void attack(Vector2 direction);
}
```

Bow and melee implement `PrimaryWeapon`. The current player factory equips bow in the coordinator and attaches melee separately to its `melee` event; there is no implemented weapon-switching UI implied by this interface.

### `BowComponent`

Implements `PrimaryWeapon` and owns bow-specific behaviour:

- Normalises the aiming direction.
- Calculates the arrow’s spawn position.
- Creates the arrow through `ProjectileFactory`.
- Registers the projectile with `EntityService`.
- Plays the attack sound.
- Triggers `attackAnimation`; PR #145's charged sprite sequence separately follows charge events.
- Enforces a 0.4-second cooldown shared by its E and right-click paths.

### `ProjectileFactory`

Constructs standard, fire, cold and grapple projectile entities with their physics, hitbox, rendering and projectile components. Their configured values are listed under [Tuning](#tuning).

## Projectile Lifecycle

`ArrowProjectileComponent` controls arrow movement and collision behaviour.

1. The arrow receives its initial velocity.
2. Combat arrows use gravity scale 0.4; grapple arrows fly with zero gravity.
3. Continuous collision detection reduces tunnelling; player collisions are filtered out.
4. On a damageable NPC collision, the arrow triggers `takeDamage`. Non-combat NPC-layer triggers are passed through.
5. Ordinary arrows become spent on a damageable hit or terrain collision after clearing a 0.5-unit spawn margin. Grapple attachment is handled separately.
6. The arrow is safely removed through `EntityService.scheduleRemoval()`.
7. Arrows are also removed after exceeding their maximum range.

Enemy death and removal are handled separately from the attack system. The current attack implementation applies damage but does not directly own the enemy lifecycle.

## Melee Attack

`MeleeComponent` already exists on main. It raycasts one world unit toward the cursor against NPC fixtures and uses the player's combat stats to apply a hit. The configured player base attack is 2. Its 0.3-second cooldown begins on an accepted attempt even when the ray misses. Terrain is not in the raycast filter, creating a source-identified through-wall concern; this has not been manually reproduced here.

## Charged Bow and Ammunition Fix — PR #145

Right-click reserves/consumes one selected combat arrow at charge start and emits `itemUsed` and `chargeStart`. No projectile is created until release. The release direction uses the current cursor aim. Speed scales from 0.3 times base speed for a tap to 1.5 times base speed after 1.5 seconds; damage and maximum range stay unchanged. E remains immediate at base speed.

The bow is not ready while charging or during its 0.4-second post-shot cooldown. Rejected E attempts preserve ammunition, return false and emit `itemUseFailed` without `primaryAttack` or `itemUsed`. Missing coordinator/weapon, busy weapon and invalid right-click aim reject charge reservation before spending ammunition. Empty inventory/selection may return early without a failure event.

Repeated charge starts and E during charging cannot spend more ammo or change the reserved arrow type. Consuming the last arrow can advance inventory selection without losing the pending release. Death cancels a charge without firing; the already-reserved arrow is not refunded. Rope and potion routes retain their separate behaviour.

See [Animations](Animations) for the draw/hold/shoot event flow.

## Tuning

Creates player arrows with the following base values:

| Arrow | Direct damage | Speed (world units/second) | Maximum range |
| --- | --- | --- | --- |
| Standard | 10 | 18 | 50 |
| Fire | 12 | 18 | 50 |
| Cold | 8 | 16 | 50 |
| Grapple | None | 22 | 50 |

All use `PLAYER_PROJECTILE`. Range is measured from the live shooter position, with spawn fallback when no shooter is supplied. Standard/fire/cold ammunition comes from inventory; grapple arrows are not consumed.

## Testing

Automated tests cover:

- Mouse-to-world attack aiming.
- One attack per `E` press.
- Missing-camera handling.
- Delegation to the active `AttackBehaviour`.
- Switching attack behaviours.
- Bow projectile spawning and direction normalisation.
- Attack sound and animation events.
- Projectile velocity, gravity, and continuous collision.
- NPC damage through the `takeDamage` event.
- One-hit behaviour.
- Ground and obstacle collision.
- Maximum-range expiry.
- Safe deferred entity removal.

Relevant test classes:

- `KeyboardPlayerInputComponentTest`
- `WeaponComponentTest`
- `BowComponentTest`
- `ArrowProjectileComponentTest`
- `EntityServiceTest`

### Mockito Combat Regression Coverage — PR #145

`PlayerCombatIntegrationTest` uses real inventory, item-use, keyboard input, weapon coordinator and bow components. Mockito supplies time, resources, sound, camera/input, event observers and entity registration. Scoped static factory mocks return mock projectiles and are closed after each test; shared services/input are reset. This tests combat routing and ammunition, not actual projectile physics or visual rendering.

Coverage includes successful shots, empty/last-arrow inventory, standard/fire/cold factory selection, cooldown expiry, arrow switching while busy, missing weapon/coordinator, one E attempt per press, shared E/right-click cooldown, charge reservation/release, death cancellation, rope non-consumption and potion/full-health behaviour.

Before the original ammo fix (`fd64fdd`), firing once and retrying during cooldown from a stack of three left **1 arrow instead of the expected 2**. The regression passes after `26f0cec`. Later charged-bow integration added protection against repeated charge starts and E during charging.

Recorded Java 21 checks on executable revision `0c08a7f` (documented at `37e5ee4`): **435 tests, zero failures/errors/skips**, plus passing `formatCheck` and `javadoc` with existing warnings. These results predate the new wrapping/climbing commits through `594edee`; those newer tests were inspected but not rerun for this wiki edit.

```bash
./gradlew :core:test --tests '*PlayerCombatIntegrationTest' --tests '*ItemUseComponentTest' --tests '*BowComponentTest'
./gradlew test
./gradlew formatCheck
./gradlew javadoc
```

Run from `source` with Java 21. Dhiren reported ammunition/counts, inventory, movement, airborne grapple, collisions/damage, skeleton death, potions and pause/death working on the earlier `70545fc` branch. That is user-reported evidence, not a visual test of the integrated charged bow or new climbing. On the current PR, manually check quick/long charge, slot changes and last-arrow release, E/right-click cooldown, rope wrapping/climbing and death cancellation. Exact aiming matrices, i-frame timing and animation overlaps remain unverified.

## Known Limitations

- Fire/cold arrows emit effect requests, but no `applyFire`/`burn`/`applyCold`/`slow` receivers were found in reviewed main/PR Java source. Direct damage works separately; ongoing burning/slowing is not established.
- The arrow uses a programmatically rendered shaft rather than final artwork.
- Enemy death/removal is outside the current attack component.
- PR #145 contains actual attack sprite integration, but its priority/overlap limitations remain documented on [Animations](Animations).

## Relevant Development Links

- [Player Attack ticket #31](https://github.com/UQcsse3200/2026-studio-2/issues/31)
- [Combined Player PR #57](https://github.com/UQcsse3200/2026-studio-2/pull/57)
- [Initial ranged attack implementation](https://github.com/UQcsse3200/2026-studio-2/commit/da6ecb86f27b45f35163c830f193335718f063d9)
- [Attack abstraction refactor](https://github.com/UQcsse3200/2026-studio-2/commit/7b4c741a9389bac113c568a3aba3b661490754ba)
- [Projectile/weapon update PR #126](https://github.com/UQcsse3200/2026-studio-2/pull/126)
- [Pending bow/mechanics/fixes PR #145](https://github.com/UQcsse3200/2026-studio-2/pull/145)
- [Reviewed weapon implementation](https://github.com/UQcsse3200/2026-studio-2/tree/594edee4b70338f7754bb469b87a416310fe02cc/source/core/src/main/com/csse3200/game/components/item/weapons)

## Contribution Attribution

The ranged-attack implementation, automated tests, attack abstraction, and initial player-system integration were completed by Dhiren Malik (`deerainn`). Movement and grapple functionality were implemented by Darcy Franklin, while later integration changes to camera handling, physics, and damage events were completed by Rohan Shirkhedkar

Later contributions include Darcy's weapon/projectile refactoring and melee implementation, Tristan Sheedy's charged-bow integration, Josiah Enns's attack-animation work, and Dhiren's ammunition fix and Mockito combat regression coverage. Inventory/item-use and elemental-item integration also include other teams' work; the player system builds on those contributions rather than claiming sole ownership.
