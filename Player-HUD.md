# Player HUD

## Introduction

Health-integration values reviewed against main `4941dba` on 15 September 2026. This page covers the UI; [Player Health and Damage](Player-Health-and-Damage) covers i-frames, hitboxes and the death-to-loss transition.

The **Player HUD** displays the player's health as a row of heart icons in the top-left corner of the screen. Each heart represents a fixed chunk of health; hearts disappear (with a flicker animation) as the player takes damage, and the row grows automatically if the player's maximum health increases (e.g. an earned extra life).

## Architecture

```mermaid
classDiagram
    class PlayerStatsDisplay {
        -Table root
        -Group heartGroup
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

### `PlayerStatsDisplay`

A `UIComponent` attached to the player entity. Owns the heart row and keeps it in sync with the player's health:

- Builds/grows heart `Image` actors in a positioned `Group`, layered over a background using a `Stack` inside the root `Table`.
- Listens for the `updateHealth` event fired by `CombatStatsComponent`.
- Plays a flicker-then-hide animation on a heart the instant it's lost.

### `CombatStatsComponent`

Tracks `health` (current) and `maxHealth` (the ceiling the HUD sizes itself against), separately:

- `getHealth()` / `setHealth()` / `addHealth()` — current-health API; health is clamped to `[0, maxHealth]`.
- `getMaxHealth()` — used by the HUD to compute how many hearts should exist.
- `addMaxHealth(int amount)` — increases `maxHealth` and heals by the same amount. This is the hook for an "earn an extra life" mechanic.

## HUD Lifecycle

Each heart is worth `HP_PER_HEART` (2) points of health. The number of hearts shown is derived using ceiling division:

```java
int maximumHearts = Math.max(1, (combatStats.getMaxHealth() + HP_PER_HEART - 1) / HP_PER_HEART);
```

Odd health values are supported: 10 HP shows five hearts, 9 HP still shows five, and 8 HP shows four. The row rounds up rather than displaying a fractional heart for every single HP.

`updatePlayerHealthUI(int health)` runs on every `updateHealth` event:

1. Grows the heart row (`growHeartsTo`) if `maxHealth` has increased since the last update — this is what makes an earned extra life show up automatically, with no separate "add a heart" call needed anywhere else.
2. Clamps the supplied health and computes visible hearts using `(cappedHealth + HP_PER_HEART - 1) / HP_PER_HEART`.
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

### Usage

#### Key Public Methods

| Method | Purpose |
| --- | --- |
| `combatStats.getMaxHealth()` | Read the player's current max health |
| `combatStats.addMaxHealth(amount)` | Increase max health and heal by `amount` — use this to grant an extra life/heart |
| `combatStats.addHealth(amount)` | Heal or damage without changing the heart count |
| `playerStatsDisplay.updatePlayerHealthUI(health)` | Normally driven by the `updateHealth` event; rarely called directly |

#### Granting an extra life

```java
CombatStatsComponent stats = player.getComponent(CombatStatsComponent.class);
stats.addMaxHealth(2); // one more heart's worth of max health
```

The next `updateHealth` event (fired automatically by `addMaxHealth` → `addHealth` → `setHealth`) will grow the heart row and show the new heart as full.

## Tuning

| Setting | Value | Purpose |
| --- | --- | --- |
| `HP_PER_HEART` | 2 | Health represented by each visible heart |
| `FLICKER_COUNT` | 3 | Repetitions when hiding a lost heart |
| `FLICKER_DURATION` | 0.1 seconds | Duration of each fade-out/fade-in step |

These UI values are separate from player health and i-frame configuration in [Player Health and Damage](Player-Health-and-Damage).

## Testing

`CombatStatsComponentTest` covers:

- `getMaxHealth()` reflects the value passed to the constructor and doesn't change when `setHealth()` is called.
- `addMaxHealth()` increases `maxHealth` and heals by the same amount; non-positive amounts are ignored.

`PlayerStatsDisplay` requires manual visual checks rather than being covered by automated UI tests: start a game, take enough damage to cross a two-HP heart boundary, check the flicker, then check row growth after `addMaxHealth`. These steps were not independently performed for this documentation update.

## Known Limitations

- **Heart counts are rounded up in two-HP units.** A one-HP hit does not always remove a visible heart; compare underlying health as well as icons when testing damage. The player currently starts with 10 HP. Invulnerability controls whether another hit is accepted; heart-flicker timing is a separate UI concern.
- **The UI `Stage` and the world renderer share one `SpriteBatch`** (`Renderer.java`). Any Scene2D `Actions` animation that changes an actor's colour/alpha (like the heart flicker) will leave the shared batch tinted unless it's reset before the next draw — `Renderer.render()` resets it to white before world rendering each frame specifically to guard against this. Keep that reset in place if you touch `Renderer.java`.
- New assets referenced via `ServiceLocator.getResourceService().getAsset(...)` must be added to the relevant screen's texture-loading list (e.g. `MainGameScreen.mainGameTextures`) or the game will crash with `Asset not loaded` the first time that UI component is created.

## Relevant Development Links

- [Player HUD Test Plan](Player-HUD-Test-Plan)
- [Player Health and Damage](Player-Health-and-Damage)
- [HUD implementation PR #62](https://github.com/UQcsse3200/2026-studio-2/pull/62)
- [Reviewed HUD source](https://github.com/UQcsse3200/2026-studio-2/blob/4941dba0d34ee05956853892d6db4384d39e6d35/source/core/src/main/com/csse3200/game/components/player/PlayerStatsDisplay.java)

## Contribution Attribution

The HUD display/artwork includes Ayooluwa Fadeyibi and the UI team's work. Team 5's health integration, including Rohan Shirkhedkar's work, supplies the combat events and configured health values. These corrections document the shared interface without reassigning UI ownership. See the existing [Player HUD Test Plan](Player-HUD-Test-Plan) for visual checks.
