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
## Intended Usage
### Necessary Entity Components
The PlayerSnapshot functionality works on any Entity that has the following Components:

 - CombatStatsComponent
 - InventoryComponent

With potential for more components to be added.

### Usage
To save a player's information for use in another game screen:
```java
game.savePlayer(Entity player)
```
is the function to call with the given player to save. Keeping it in the GdxGame.java class, which is only disposed of when the entire game is exited.

Then to restore the saved player data on a new player entity you call:
```java
game.restorePlayerState(Entity player)
```
This updates specific necessary components to the saved values.


## Testing Plan
