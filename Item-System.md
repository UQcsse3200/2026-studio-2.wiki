---

## Item System

The **Item System** defines the collectible and usable items that can be stored in the player's inventory. Each item extends the abstract `Item` class and contains shared information such as item type, item ID, name, description, and quantity.

### Key Components

#### `Item`

The abstract base class for all item types. It stores common item information, including:

- Item type
- Item ID
- Item name
- Description
- Quantity

Item fields are private and accessed through getter methods to protect item data from being modified directly.

#### `ItemType`

An enum used to identify item categories in the inventory, such as `ARROW`, `RopeArrow`, and `CONSUMABLE`.

#### `ItemId`

A numeric identifier used to distinguish specific item kinds, such as standard arrows, rope arrows, and consumables.

#### `ItemComponent`

A component attached to item entities in the world. It stores the `Item` that the player receives when the entity is collected.

#### `Arrow`

The abstract base class for arrow items. It stores arrow-related attributes such as damage, range, ammo consumption, and cooldown.

#### `Consumable`

The abstract base class for consumable items.

---

## Item Usage

Items are used through `ItemUseComponent`. Player input triggers the `"attack"` event, and `ItemUseComponent` uses the currently selected inventory item.

| **Selected Item** | **Behaviour** |
|---|---|
| `ARROW` | Removes one standard arrow and triggers `"arrowFired"` |
| `RopeArrow` | Does not reduce quantity, applies cooldown, and triggers `"grappleFire"` |
| `CONSUMABLE` | Removes one consumable and restores player health |

---

### Key Public Methods

| **Method** | **Purpose** |
|---|---|
| `getItemType()` | Get the item's inventory type |
| `getItemId()` | Get the item's unique numeric ID |
| `getQuantity()` | Get the current item quantity |
| `removeQuantity(amount)` | Reduce item quantity when used |
| `getDamage()` | Get arrow damage |
| `getRange()` | Get arrow range |
| `getCooldown()` | Get rope arrow cooldown |
| `useArr()` | Use a standard arrow |
| `useConsumable()` | Use a consumable item |

---

### Example Usage

```java
StandardArr arrow = new StandardArr(5);

if (arrow.useArr()) {
  int damage = arrow.getDamage();
  float range = arrow.getRange();
}

HealthPotion potion = new HealthPotion(2);

if (potion.useConsumable()) {
  int healing = potion.getTreatment();
}

---

## Testing

Item tests cover the main behaviours of the system, including:

- Item data storage through `ItemComponent`
- Standard arrow usage and quantity reduction
- Separate handling of standard arrows and rope arrows
- Rope arrow cooldown without ammo consumption
- Consumable usage and health restoration
- Item-use success and failure events

These tests ensure that items keep their expected attributes and that `ItemUseComponent` correctly handles arrows, rope arrows, and consumables.