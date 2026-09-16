# Player HUD

## Introduction

Health-integration values reviewed against main `4941dba` on 15 September 2026; the Inventory Hotbar section below was added against main `81f7bf0c` on 16 September 2026. This page covers the UI; [Player Health and Damage](Player-Health-and-Damage) covers i-frames, hitboxes and the death-to-loss transition, and [Player Inventory](Player-inventory) covers the inventory data model behind the hotbar.

The **Player HUD** displays the player's health as a row of heart icons in the top-left corner of the screen, and the player's hotbar as a row of item slots along the bottom edge. Hearts disappear (with a flicker animation) as the player takes damage, and the row grows automatically if the player's maximum health increases (e.g. an earned extra life); the hotbar redraws itself whenever the inventory or selection changes.

## Architecture

```mermaid
classDiagram
    class UIComponent {
        <<abstract>>
    }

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

    UIComponent <|-- PlayerStatsDisplay
    PlayerStatsDisplay --> CombatStatsComponent : reads
    CombatStatsComponent ..> PlayerStatsDisplay : "updateHealth" event
```

![UML class diagram of PlayerStatsDisplay: it extends UIComponent, reads CombatStatsComponent, composes Table/Group/Image/Texture actors, and depends on ServiceLocator](player-stats-display-uml.png)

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

## Inventory Hotbar

### `InventoryBarDisplay`

A second `UIComponent` on the player entity, positioned along the bottom edge of the screen. It renders the first row of the inventory (the hotbar) as a row of `Table`-based slots, each drawn with a rounded nine-patch background rather than an image atlas:

```mermaid
classDiagram
    class UIComponent {
        <<abstract>>
    }

    class InventoryBarDisplay {
        -Table root
        -Table table
        +create()
        -populateSlots()
        -createSlot(ItemType item, int count, boolean selected) Table
        -createEmptySlot(boolean selected) Table
        -refresh()
        -hideBar()
        -showBar()
    }

    class InventoryComponent {
        -List~InventorySlot~ slots
        +getHotbarSlotCount() int
        +getSelectedSlotIndex() int
        +getSlot(int index) InventorySlot
    }

    UIComponent <|-- InventoryBarDisplay
    InventoryBarDisplay --> InventoryComponent : reads (fetched live, not cached)
    InventoryComponent ..> InventoryBarDisplay : "inventoryChanged" event
    InventoryBarDisplay ..> InventorySlotStyle : styles slots
```

![UML class diagram of InventoryBarDisplay: it extends UIComponent, reads InventoryComponent live on every refresh, and depends on InventorySlotStyle and ServiceLocator](inventory-bar-display-uml.png)

`InventoryComponent` and `InventorySlot` are the data model; see [Player Inventory](Player-inventory) for how items are added, stacked and swapped. This page only covers how that state gets drawn.

- Listens for four events fired on the player entity: `inventoryChanged` and `inventorySelectionChanged` both trigger a full `populateSlots()` rebuild; `backpackOpened` / `backpackClosed` hide and show the hotbar so it doesn't compete with the full inventory grid.
- `populateSlots()` clears the table and rebuilds one slot per hotbar index (`inventory.getHotbarSlotCount()`), asking `InventoryComponent` for the slot at each index rather than keeping its own copy of the state.
- Each slot's background comes from `InventorySlotStyle` — a shared, cached `NinePatchDrawable` per state (normal vs. selected), rather than a separate texture per slot.
- Occupied slots (`createSlot`) show the item's icon (looked up via `ItemType.getTexturePath()`) and a `x<count>` label; empty slots (`createEmptySlot`) are just the background.

### Hotbar Lifecycle

Unlike the heart row, the hotbar is rebuilt rather than incrementally updated — `populateSlots()` calls `table.clearChildren()` and recreates every slot actor from scratch on every `inventoryChanged` / `inventorySelectionChanged` event. This is simpler than the heart row's pool-and-hide approach, but means the hotbar redraws in full for a change to any one slot (e.g. selecting a different item redraws all eight slots, not just the two whose selection state changed).

## Tuning

| Setting | Value | Purpose |
| --- | --- | --- |
| `HP_PER_HEART` | 2 | Health represented by each visible heart |
| `FLICKER_COUNT` | 3 | Repetitions when hiding a lost heart |
| `FLICKER_DURATION` | 0.1 seconds | Duration of each fade-out/fade-in step |
| `SLOT_WIDTH` / `SLOT_HEIGHT` | 90px | Size of each hotbar slot |
| `SLOT_SPACING` | 10px | Gap between hotbar slots |
| `ICON_SIZE` | 56px | Size of the item icon drawn inside a slot |

These UI values are separate from player health and i-frame configuration in [Player Health and Damage](Player-Health-and-Damage).

## Testing

`CombatStatsComponentTest` covers:

- `getMaxHealth()` reflects the value passed to the constructor and doesn't change when `setHealth()` is called.
- `addMaxHealth()` increases `maxHealth` and heals by the same amount; non-positive amounts are ignored.

`PlayerStatsDisplay` requires manual visual checks rather than being covered by automated UI tests: start a game, take enough damage to cross a two-HP heart boundary, check the flicker, then check row growth after `addMaxHealth`. These steps were not independently performed for this documentation update.

`InventoryBarDisplay` also has no dedicated test class and needs the same kind of manual check: pick up, drop and select items, and confirm the hotbar redraws, the selected-slot border moves, and the bar hides while the backpack is open. The underlying data it reads is covered by `InventoryComponentTest` — see [Player Inventory § Testing](Player-inventory#testing). These steps were likewise not independently performed for this documentation update.

## Known Limitations

- **Heart counts are rounded up in two-HP units.** A one-HP hit does not always remove a visible heart; compare underlying health as well as icons when testing damage. The player currently starts with 10 HP. Invulnerability controls whether another hit is accepted; heart-flicker timing is a separate UI concern.
- **The UI `Stage` and the world renderer share one `SpriteBatch`** (`Renderer.java`). Any Scene2D `Actions` animation that changes an actor's colour/alpha (like the heart flicker) will leave the shared batch tinted unless it's reset before the next draw — `Renderer.render()` resets it to white before world rendering each frame specifically to guard against this. Keep that reset in place if you touch `Renderer.java`.
- New assets referenced via `ServiceLocator.getResourceService().getAsset(...)` must be added to the relevant screen's texture-loading list (e.g. `MainGameScreen.mainGameTextures`) or the game will crash with `Asset not loaded` the first time that UI component is created.
- **`InventoryBarDisplay.populateSlots()` assumes the entity has an `InventoryComponent`.** It calls `entity.getComponent(InventoryComponent.class)` and immediately dereferences the result with no null check; attaching `InventoryBarDisplay` to an entity without an `InventoryComponent` throws a `NullPointerException` the first time the hotbar refreshes.

## Relevant Development Links

- [Player HUD & Menus Test Plan](https://github.com/UQcsse3200/2026-studio-2/wiki/Player-HUD-&-Menus-Test-Plan)
- [Player Health and Damage](Player-Health-and-Damage)
- [Player Inventory](Player-inventory)
- [HUD implementation PR #62](https://github.com/UQcsse3200/2026-studio-2/pull/62)
- [Reviewed HUD source](https://github.com/UQcsse3200/2026-studio-2/blob/4941dba0d34ee05956853892d6db4384d39e6d35/source/core/src/main/com/csse3200/game/components/player/PlayerStatsDisplay.java)
- [Reviewed hotbar source](https://github.com/UQcsse3200/2026-studio-2/blob/81f7bf0c/source/core/src/main/com/csse3200/game/components/inventory/InventoryBarDisplay.java)

## Contribution Attribution

The HUD display/artwork includes Ayooluwa Fadeyibi and the UI team's work. Team 5's health integration, including Rohan Shirkhedkar's work, supplies the combat events and configured health values. Ayooluwa Fadeyibi also implemented the `InventoryBarDisplay` hotbar covered above. These corrections document the shared interface without reassigning UI ownership. See the existing [Player HUD Test Plan](Player-HUD-Test-Plan) for visual checks.
