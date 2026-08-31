# Player HUD

## Introduction

The **Player HUD** displays the player's health as a row of heart icons in the top-left corner of the screen. Each heart represents a fixed chunk of health; hearts disappear (with a flicker animation) as the player takes damage, and the row grows automatically if the player's maximum health increases (e.g. an earned extra life).

---

## Key Components

### `PlayerStatsDisplay`
A `UIComponent` attached to the player entity. Owns the heart row and keeps it in sync with the player's health:
- Builds/grows the row of heart `Image` actors inside a `Table`.
- Listens for the `updateHealth` event fired by `CombatStatsComponent`.
- Plays a flicker-then-hide animation on a heart the instant it's lost.

### `CombatStatsComponent`
Tracks `health` (current) and `maxHealth` (the ceiling the HUD sizes itself against), separately:
- `getHealth()` / `setHealth()` / `addHealth()` — existing current-health API, unchanged and intentionally uncapped (health may exceed `maxHealth`, e.g. from an overheal effect).
- `getMaxHealth()` — used by the HUD to compute how many hearts should exist.
- `addMaxHealth(int amount)` — increases `maxHealth` and heals by the same amount. This is the hook for an "earn an extra life" mechanic.

---

## Implementation

Each heart is worth `HP_PER_HEART` (25) points of health. The number of hearts shown is derived, not hardcoded:

```java
int maxHearts = combatStats.getMaxHealth() / HP_PER_HEART;
```

This means the heart-to-health math only makes sense if a player's `maxHealth` is an exact multiple of `HP_PER_HEART`, and if damage sources deal damage in matching increments (see [Gotchas](#gotchas) below).

`updatePlayerHealthUI(int health)` runs on every `updateHealth` event:
1. Grows the heart row (`growHeartsTo`) if `maxHealth` has increased since the last update — this is what makes an earned extra life show up automatically, with no separate "add a heart" call needed anywhere else.
2. Computes how many hearts should currently be visible from `health / HP_PER_HEART`.
3. For each heart, compares its *current* visibility to what it *should* be:
   - Visible → should hide: plays the flicker animation, then hides it.
   - Hidden → should show: reappears instantly (health restored / new heart earned), no animation.
   - No change: left alone. This comparison is what stops the flicker from re-triggering every time the event fires.

The flicker itself uses libGDX's `Actions` API — fade out/in a few times, then hide and reset the actor's colour so it's ready to reappear at full opacity later:

```java
heart.addAction(
    Actions.sequence(
        Actions.repeat(FLICKER_COUNT,
            Actions.sequence(Actions.fadeOut(FLICKER_DURATION), Actions.fadeIn(FLICKER_DURATION))),
        Actions.run(() -> {
          heart.setVisible(false);
          heart.setColor(1f, 1f, 1f, 1f);
        })));
```

### UML Diagram

```mermaid
classDiagram
    class PlayerStatsDisplay {
        -Table table
        -List~Image~ heartImages
        -Texture heartTexture
        -CombatStatsComponent combatStats
        +create()
        +updatePlayerHealthUI(int health)
        -growHeartsTo(int desiredCount)
        -flickerAndHide(Image heart)
    }

    class CombatStatsComponent {
        -int health
        -int maxHealth
        -int baseAttack
        +getHealth() int
        +getMaxHealth() int
        +setHealth(int)
        +addHealth(int)
        +addMaxHealth(int)
        +hit(CombatStatsComponent attacker)
    }

    PlayerStatsDisplay --> CombatStatsComponent : reads
    CombatStatsComponent ..> PlayerStatsDisplay : "updateHealth" event
```

---

## Usage

### Key Public Methods

| Method | Purpose |
| --- | --- |
| `combatStats.getMaxHealth()` | Read the player's current max health |
| `combatStats.addMaxHealth(amount)` | Increase max health and heal by `amount` — use this to grant an extra life/heart |
| `combatStats.addHealth(amount)` | Heal or damage without changing the heart count |
| `playerStatsDisplay.updatePlayerHealthUI(health)` | Normally driven by the `updateHealth` event; rarely called directly |

### Granting an extra life

```java
CombatStatsComponent stats = player.getComponent(CombatStatsComponent.class);
stats.addMaxHealth(HP_PER_HEART); // e.g. 25 — one more heart's worth of max health
```

The next `updateHealth` event (fired automatically by `addMaxHealth` → `addHealth` → `setHealth`) will grow the heart row and show the new heart as full.

---

## Gotchas

- **`HP_PER_HEART` must reconcile with the numbers around it.** It currently assumes 25 damage per hit. If an enemy's `baseAttack` in `NPCs.json` doesn't divide evenly into 25, or the player's `health` in `player.json` isn't a clean multiple of 25, hearts will lag behind or drop out of sync with actual damage taken (e.g. it took several hits instead of one to lose a heart when an enemy's `baseAttack` was 10, not 25). Keep these three numbers consistent whenever combat balance changes.
- **The UI `Stage` and the world renderer share one `SpriteBatch`** (`Renderer.java`). Any Scene2D `Actions` animation that changes an actor's colour/alpha (like the heart flicker) will leave the shared batch tinted unless it's reset before the next draw — `Renderer.render()` resets it to white before world rendering each frame specifically to guard against this. Keep that reset in place if you touch `Renderer.java`.
- New assets referenced via `ServiceLocator.getResourceService().getAsset(...)` must be added to the relevant screen's texture-loading list (e.g. `MainGameScreen.mainGameTextures`) or the game will crash with `Asset not loaded` the first time that UI component is created.

---

## Testing

`CombatStatsComponentTest` covers:
- `getMaxHealth()` reflects the value passed to the constructor and doesn't change when `setHealth()` is called.
- `addMaxHealth()` increases `maxHealth` and heals by the same amount; non-positive amounts are ignored.

`PlayerStatsDisplay` is currently verified manually (start a game, take damage, confirm hearts drop one at a time with the flicker, confirm the row grows after `addMaxHealth`) rather than via automated UI tests.
