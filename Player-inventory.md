# Player Inventory System

## Introduction

The **Player Inventory System** manages items owned by the player and provides the underlying storage structure used by the hotbar and backpack interfaces.

The inventory is implemented as a **slot-based grid**, where each physical position is represented by an `InventorySlot`. Each occupied slot stores an `ItemType` and its quantity, while empty slots remain available for newly collected item types.

By default, the player inventory contains **3 rows and 8 columns**, providing 24 inventory slots. The first row is used as the player's **hotbar**, while the remaining rows provide additional backpack storage.

The system supports:

- Adding and removing items
- Item stacking by `ItemType`
- Physical inventory slots
- Item selection
- Next/previous item switching
- Hotbar selection
- Slot swapping
- Dynamic inventory expansion
- Inventory and selection change events

---

## Key Components

### `InventoryComponent`

`InventoryComponent` is the main component responsible for managing the player's inventory state.

It maintains:

- The inventory slot list
- Number of rows and columns
- Inventory capacity
- Currently selected slot
- Item quantities
- Gold

All modifications to the inventory are performed through this component.

### `InventorySlot`

`InventorySlot` represents one physical position inside the inventory.

Each occupied slot stores:

- An `ItemType`
- The quantity of that item

For example:

```text
InventorySlot
├── ItemType: ARROW
└── Quantity: 10
```

An empty slot contains no `ItemType` and has a quantity of zero.

`InventorySlot` is immutable. Inventory contents are therefore modified through `InventoryComponent` rather than by directly changing individual slots.

### `InventoryBarDisplay`

`InventoryBarDisplay` displays the **first row** of the inventory as the player's hotbar.

It displays:

- Hotbar slot number
- Item icon
- Item name
- Quantity
- Current selection

The hotbar reads directly from `InventoryComponent`, so it does not maintain a separate inventory state.

### `BackpackDisplay`

`BackpackDisplay` displays the complete inventory grid.

It provides a visual representation of:

- Occupied slots
- Empty slots
- Item quantities
- Item icons
- Selected slot
- Selected item information

The backpack dimensions are based on the rows and columns stored by `InventoryComponent`.

---

## Implementation

### Inventory Structure

Internally, the inventory is represented using:

```java
List<InventorySlot> slots;
```

The default inventory has:

| Property | Value |
| --- | --- |
| Rows | 3 |
| Columns | 8 |
| Capacity | 24 |

The first row is treated as the hotbar:

```text
┌────┬────┬────┬────┬────┬────┬────┬────┐
│ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │ 7  │ 8  │  ← Hotbar
├────┼────┼────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │    │    │
├────┼────┼────┼────┼────┼────┼────┼────┤
│    │    │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┴────┴────┘
                    Backpack
```

The maximum number of columns is **9**, allowing each hotbar position to correspond with number keys `1–9`.

### Item Stacking

Items are grouped by `ItemType`.

When an item is added, the inventory first searches for an existing stack of the same type.

For example:

```text
ARROW × 5
    +
ARROW × 3
    ↓
ARROW × 8
```

If no existing stack is found, the item is placed into the first available empty slot.

If no empty slot exists, the add operation fails and the inventory remains unchanged.

### Item Removal

Removing part of a stack reduces its quantity:

```text
ARROW × 10

Remove 3

ARROW × 7
```

When the quantity reaches zero, the slot becomes empty:

```text
ARROW × 3

Remove 3

EMPTY
```

If the requested quantity is greater than the amount currently stored, the operation fails without modifying the inventory.

### Item Selection

`InventoryComponent` tracks the currently selected physical slot.

A slot can be selected directly, including an empty slot. This allows the selected hotbar position to remain meaningful even when no item is stored in that position.

The inventory also supports cycling through owned items using next and previous selection.

Empty slots are skipped during cycling:

```text
[ARROW] [EMPTY] [ROPE ARROW] [EMPTY]
   ▲

            selectNext()

[ARROW] [EMPTY] [ROPE ARROW] [EMPTY]
                    ▲
```

Selection wraps around when the beginning or end of the inventory is reached.

### Inventory Expansion

The inventory can dynamically increase its capacity.

`addRow()` adds another complete row:

```text
3 × 8 = 24 slots

       ↓ addRow()

4 × 8 = 32 slots
```

`addColumn()` adds another column:

```text
3 × 8

  ↓ addColumn()

3 × 9
```

The maximum number of columns is 9.

Existing items are preserved when the inventory dimensions change.

### Slot Swapping

Two physical slots can be exchanged using `swapSlots()`.

```text
Before:

Slot 1          Slot 2
ARROW × 10      ROPE ARROW × 1

After:

Slot 1          Slot 2
ROPE ARROW × 1  ARROW × 10
```

This provides the underlying functionality required for future inventory organisation features such as drag-and-drop rearrangement.

### Events

Inventory changes are communicated through the game's event system.

| Event | Description |
| --- | --- |
| `inventoryChanged` | Triggered when inventory contents or structure changes |
| `inventorySelectionChanged` | Triggered when the selected inventory slot changes |

The display components listen to these events and refresh their UI when required.

This keeps the inventory logic separated from its presentation.

---

## UML Diagram

```mermaid
classDiagram

class Component

class InventoryComponent {
    -List~InventorySlot~ slots
    -int rows
    -int columns
    -int gold
    -int selectedSlotIndex

    +addItem(ItemType item, int quantity) boolean
    +removeItem(ItemType item, int quantity) boolean
    +getItemCount(ItemType item) int
    +hasItem(ItemType item) boolean
    +isFull() boolean

    +selectSlot(int index)
    +selectNext()
    +selectPrevious()
    +getSelectedItem() ItemType
    +getSelectedSlotIndex() int

    +getSlot(int index) InventorySlot
    +getSlots() List~InventorySlot~
    +getCapacity() int
    +getRows() int
    +getColumns() int
    +getHotbarSlotCount() int

    +addRow()
    +addColumn()
    +swapSlots(int firstIndex, int secondIndex)
}

class InventorySlot {
    -ItemType itemType
    -int quantity

    +getItemType() ItemType
    +getQuantity() int
    +isEmpty() boolean
}

class InventoryBarDisplay {
    +create()
}

class BackpackDisplay {
    +create()
    +showBackpack()
    +hideBackpack()
    +toggleBackpack()
}

Component <|-- InventoryComponent
InventoryComponent "1" *-- "*" InventorySlot : contains
InventoryBarDisplay --> InventoryComponent : displays hotbar
BackpackDisplay --> InventoryComponent : displays inventory
```

`InventoryComponent` acts as the central source of inventory state, while `InventoryBarDisplay` and `BackpackDisplay` are responsible for presenting that state to the player.

---

## Usage

The inventory component is attached to the player entity and can then be accessed by other player components.

Typical inventory operations include:

1. Adding an item
2. Checking whether an item exists
3. Checking its quantity
4. Selecting an inventory position
5. Removing an item
6. Expanding or rearranging inventory slots

Inventory UI components react to inventory events rather than maintaining separate copies of the player's inventory.

---

## Key Public Methods

### Item Management

| Method | Description |
| --- | --- |
| `addItem(ItemType item, int quantity)` | Adds an item quantity to the inventory |
| `removeItem(ItemType item, int quantity)` | Removes an item quantity from the inventory |
| `getItemCount(ItemType item)` | Returns the stored quantity of an item |
| `hasItem(ItemType item)` | Checks whether the inventory contains an item |
| `isFull()` | Checks whether all physical slots are occupied |

### Selection

| Method | Description |
| --- | --- |
| `selectSlot(int index)` | Selects a physical inventory slot |
| `selectNext()` | Selects the next occupied slot |
| `selectPrevious()` | Selects the previous occupied slot |
| `getSelectedItem()` | Returns the currently selected item |
| `getSelectedSlotIndex()` | Returns the currently selected slot index |

### Inventory Structure

| Method | Description |
| --- | --- |
| `getSlot(int index)` | Returns a specific inventory slot |
| `getSlots()` | Returns the current inventory slots |
| `getCapacity()` | Returns total inventory capacity |
| `getRows()` | Returns the number of rows |
| `getColumns()` | Returns the number of columns |
| `getHotbarSlotCount()` | Returns the number of hotbar positions |
| `addRow()` | Adds another inventory row |
| `addColumn()` | Adds another inventory column |
| `swapSlots(int firstIndex, int secondIndex)` | Swaps two physical inventory slots |

---

## Example Usage

### Creating an Inventory

Create an inventory using the default dimensions:

```java
InventoryComponent inventory = new InventoryComponent(0);
```

This creates the default **3 × 8 inventory**.

A custom inventory can also be created:

```java
InventoryComponent inventory =
    new InventoryComponent(0, 4, 8);
```

This creates a **4 × 8 inventory** with 32 slots.

### Adding Items

```java
inventory.addItem(ItemType.ARROW, 10);
```

If arrows already exist in the inventory, the quantity is added to the existing stack:

```java
inventory.addItem(ItemType.ARROW, 5);

// ARROW quantity is now 15
```

### Checking Items

```java
if (inventory.hasItem(ItemType.ARROW)) {
    int arrows = inventory.getItemCount(ItemType.ARROW);
}
```

### Removing Items

```java
inventory.removeItem(ItemType.ARROW, 3);
```

If the inventory previously contained 10 arrows, it will now contain 7.

### Selecting Items

Select a physical slot directly:

```java
inventory.selectSlot(0);
```

Cycle between occupied inventory slots:

```java
inventory.selectNext();
inventory.selectPrevious();
```

The selected item can then be retrieved:

```java
ItemType selectedItem = inventory.getSelectedItem();
```

### Expanding the Inventory

Add another row:

```java
inventory.addRow();
```

Add another column:

```java
inventory.addColumn();
```

### Swapping Slots

```java
inventory.swapSlots(0, 1);
```

This exchanges the contents of the first and second physical inventory slots.

---

## Testing

The Inventory System is tested independently from player interaction and item-use behaviour.

### Item Storage

Tests verify that:

- Items can be added successfully.
- Multiple additions of the same `ItemType` are stacked correctly.
- Different item types occupy separate slots.
- Item quantities can be queried correctly.

### Capacity

Tests verify that:

- Inventory capacity matches its configured dimensions.
- Items cannot be added when no slot is available.
- Invalid inventory dimensions are rejected.
- Column count cannot exceed the maximum supported value.

### Item Removal

Tests verify that:

- Item quantities decrease correctly.
- A slot becomes empty when its quantity reaches zero.
- Removing more items than are available fails without corrupting inventory state.

### Selection

Tests verify that:

- Slots can be selected directly.
- Next and previous selection skip empty slots.
- Selection wraps around the inventory.
- Selection remains valid when the selected item is removed.

### Inventory Expansion

Tests verify that:

- Adding a row increases inventory capacity correctly.
- Adding a column preserves existing item positions.
- Selection remains associated with the correct item after structural changes.

### Slot Swapping

Tests verify that:

- Two occupied slots can be swapped.
- Occupied and empty slots can be swapped.
- Selection and inventory events remain consistent after swapping.