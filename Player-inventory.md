# Player Inventory

## Introduction

The **Player Inventory System** manages items owned by the player. It uses a slot-based grid to support item storage, stacking, selection, hotbar access, and inventory expansion.

By default, the inventory contains **3 rows × 8 columns (24 slots)**. The first row is used as the player's hotbar.

---

## Key Components

### `InventoryComponent`
The main component responsible for inventory state and operations, including:
- Adding and removing items
- Item selection
- Item sorting by Itemid
- Inventory capacity
- Slot swapping and expansion

### `InventorySlot`
Represents one physical inventory slot containing an `ItemType` and its quantity. Empty slots contain no item.

### `InventoryBarDisplay`
Displays the first row of the inventory as the player's hotbar.

### `BackpackDisplay`
Displays the complete inventory grid and selected item information.

---

## Implementation

The inventory stores its slots using:

```java
List<InventorySlot> slots;
```

Items of the same `ItemType` are stacked together. New item types are placed into the first available empty slot.

The first inventory row acts as the hotbar:

```text
┌────┬────┬────┬────┬────┬────┬────┬────┐
│ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │ 7  │ 8  │  Hotbar
├────┼────┼────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┴────┴────┘
```

Inventory changes trigger `inventoryChanged`, while selection changes trigger `inventorySelectionChanged`. UI components listen to these events and update automatically.

### UML Diagram

```mermaid
classDiagram
    class InventoryComponent {
        -List~InventorySlot~ slots
        -int rows
        -int columns
        -int selectedSlotIndex
        +addItem(ItemType, int) boolean
        +removeItem(ItemType, int) boolean
        +selectSlot(int)
        +selectNext()
        +selectPrevious()
        +swapSlots(int, int)
        +sortByItemId()
    }

    class InventorySlot {
        -ItemType itemType
        -int quantity
        +getItemType() ItemType
        +getQuantity() int
        +isEmpty() boolean
    }

    InventoryComponent "1" *-- "*" InventorySlot
```

---

## Usage

### Key Public Methods

| Method | Purpose |
| --- | --- |
| `addItem(item, quantity)` | Add items to the inventory |
| `removeItem(item, quantity)` | Remove items |
| `getItemCount(item)` | Get an item's quantity |
| `hasItem(item)` | Check whether an item exists |
| `selectSlot(index)` | Select a specific slot |
| `selectNext()` / `selectPrevious()` | Cycle between owned items |
| `swapSlots(a, b)` | Swap two inventory slots |
| `sortByItemId()` | Sort item by itemid |
| `addRow()` / `addColumn()` | Expand the inventory |

### Example Usage

```java
InventoryComponent inventory = new InventoryComponent(0);

inventory.addItem(ItemType.ARROW, 10);
inventory.addItem(ItemType.RopeArrow, 1);

inventory.selectSlot(0);

int arrows = inventory.getItemCount(ItemType.ARROW);

inventory.removeItem(ItemType.ARROW, 1);
```

---

## Testing

Inventory tests cover the main behaviours of the system, including:

- Adding, stacking, and removing items
- Inventory capacity
- Item selection, switching and sorting
- Slot swapping
- Row and column expansion
- Invalid inventory operations

These tests ensure that `InventoryComponent` maintains a consistent inventory state when items or the inventory structure change.