# Player Snapshot System

## Introduction

`PlayerSnapshot` preserves health, gold and inventory when a screen transition replaces the player entity. `GdxGame` holds the snapshot and applies it to the replacement player. For example, a level-to-minigame transition can dispose of one player and later create another without losing those values.

This is an in-memory transition mechanism. Persistent save slots and checkpoint progress are handled separately.

## Architecture

```mermaid
classDiagram
    class GdxGame {
        -PlayerSnapshot playerSnapshot
        +savePlayerState(Entity player) void
        +restorePlayerState(Entity player) void
    }
    class PlayerSnapshot {
        -int health
        -int gold
        -List~InventorySlot~ inventory
        +capture(Entity player)$ PlayerSnapshot
        +applyTo(Entity player) void
    }
    class Entity
    class CombatStatsComponent {
        +getHealth() int
        +setHealth(int health) void
    }
    class InventoryComponent {
        +getGold() int
        +setGold(int gold) void
        +getSlots() List~InventorySlot~
        +setSlots(List~InventorySlot~ slots) void
    }
    GdxGame --> PlayerSnapshot : stores
    PlayerSnapshot ..> Entity : captures and restores
    PlayerSnapshot ..> CombatStatsComponent : health
    PlayerSnapshot ..> InventoryComponent : gold and slots
```

## Intended Usage

### Necessary Entity Components

Both the source and destination players require:

- `CombatStatsComponent`
- `InventoryComponent`

### Usage

Before disposing of the outgoing player:

```java
game.savePlayerState(player);
```

After creating the destination player and its components:

```java
game.restorePlayerState(player);
```

If no snapshot exists, restoration leaves the destination player unchanged.

## Screen Transition Lifecycle

```mermaid
sequenceDiagram
    participant Outgoing as Outgoing screen
    participant Game as GdxGame
    participant Snapshot as PlayerSnapshot
    participant Destination as Destination screen
    participant Player as Replacement player
    Outgoing->>Game: savePlayerState(player)
    Game->>Snapshot: capture(player)
    Snapshot-->>Game: Saved snapshot
    Note over Outgoing,Destination: Screen transition
    Destination->>Player: Create player with required components
    Destination->>Game: restorePlayerState(player)
    alt Snapshot exists
        Game->>Snapshot: applyTo(player)
        Snapshot->>Player: Restore health, gold and inventory
    else No snapshot
        Note over Game,Player: Keep initial player state
    end
```

## Testing

`PlayerSnapshotTest` contains three regressions covering inventory-copy independence, restored inventory usability and preservation of slot layout, including empty slots.

When adding a field, update capture and restoration together and add a round-trip test. A gameplay transition should also confirm that health, gold and inventory match the expected saved values.

### Manual Transition Check

1. Pick up items, take damage and collect gold; record health, gold and inventory slots.
2. Enter the Cyclops minigame through a screen transition.
3. Complete the minigame and return to the level flow.
4. Compare the restored state with the expected values, accounting for any intended minigame rewards.

See [Player — Testing](Player#testing) for the reviewed revision and project test commands.
