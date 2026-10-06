# Player Snapshot System
The PlayerSnapshot system is a method for saving/storing key player information when switching between game screens. For example, after level 1 the cyclops minigame appears via a cutscene. This minigame and cutscene are separate screens in the game, so all entities (including the player) are discarded in the switching of screens. This system aims to prevent that by saving data like gold, health and items that the player currently has and updating a newly generated player when the next level appear.s

## Architecture
```mermaid
classDiagram

  class GdxGame{
    -PlayerSnapshot playerSnapshot
    +savePlayerState(Entity player) void
    +restorePlayerState(Entity player) void
  }

  class PlayerSnapshot{
    -int health
    -int gold
    -List~InventorySlot~ inventory
    -PlayerSnapshot(int health, int gold, List~Inventory~ inventory)
    +static capture(Entity player) PlayerSnapshot$
    +applyTo(Entity player) void
  }
```