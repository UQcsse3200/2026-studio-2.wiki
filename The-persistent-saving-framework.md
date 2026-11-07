# Persistent Saving Framework

## Table of Contents

- [Overview](#overview)
- [Purpose](#purpose)
- [Architecture](#architecture)
- [Core Components](#core-components)
- [Data Structure](#data-structure)
- [Save Flows](#save-flows)
- [Load Flows](#load-flows)
- [Tutorial Completion Tracking](#tutorial-completion-tracking)
- [Event Flow Reference](#event-flow-reference)
- [File Storage and Slots](#file-storage-and-slots)
- [Error Handling](#error-handling)
- [Testing](#testing)
- [Design Notes](#design-notes)
- [Appendix: Mermaid Diagrams](#appendix-mermaid-diagrams)

---

## Overview

The Persistent Saving Framework is responsible for serialising and restoring the player's game state between sessions. It supports:

- **Checkpoint-based autosaves:** Triggered automatically when the player activates a checkpoint.
- **Slot-based saves:** Up to `SLOT_COUNT` independent save files persisted to disk.
- **Save completion tracking:** Marks saves as `Completed` when the player finishes the game through the WIN path or Calypso boss defeat.
- **Tutorial progression tracking:** Persists which tutorial steps have been completed across sessions.
- **Deferred world/player restoration:** Pending save state is staged and applied at the appropriate time after level/area loading to avoid race conditions.
- **Event-driven architecture:** Decouples save triggers, such as checkpoints and game end, from persistence logic through the game's event handlers.

## Purpose

This framework exists to allow players to:

1. Return to their progress at the last activated checkpoint through autosaving.
2. Manage multiple save slots from the Load/Save screen.
3. See completion status (`Completed`) on finished runs in the save selection UI.
4. Resume tutorial progress correctly across sessions, deaths, and reloads.
5. Restore player stats, inventory-related state, and world state relevant to the active level.

## Architecture

The saving system is divided into data, persistence, orchestration, events, UI, and trigger components. Communication is primarily event-driven through `ServiceLocator` event handlers, with `GdxGame` acting as the central coordinator.

### Checkpoint autosave flow

```text
CheckpointComponent (trigger)
    └── GameArea / Events
        └── GameSaveEventHandler ("autosave")
            └── LevelsGameScreen
                └── GdxGame.autosave(level, area)
                    └── SaveManager.save(slot, SaveFile)
                        └── Disk (serialised SaveFile)
```

### Game completion flow

```text
Game End (WIN / Boss Defeat)
    └── GameEndEventHandler("gameEnd", WIN)
        OR direct call on boss defeat
            └── LevelsGameScreen / GdxGame.markSaveCompleted()
                └── SaveManager.save(activeSlot, completed SaveFile)
```

### Load flow

```text
LoadSaveDisplay ("Load", slot)
    └── GdxGame.loadGame(slot)
        └── SaveManager.get(slot)
            └── SaveFile stored as pending state
                └── Applied later through:
                    ├── applyPendingSavePlayer()
                    └── applyPendingSaveWorld()
```

## Core Components

### `SaveFile` (Data Model)

`com.csse3200.game.files.SaveFile` is the serialisable data container representing a single save slot's state.

**Responsibilities:**

- Hold player state.
- Store current level and area context.
- Track completion flags.
- Store completed tutorial identifiers.
- Hold entity state snapshots.
- Store metadata, including the last-modified timestamp.

**Usage:**

A `SaveFile` is constructed at save time, written by `SaveManager`, then read back and held as pending state by `GdxGame` when loading a save.

**Key characteristics:**

- `currentLevel`: Current level identifier, such as `level1`, `level2`, `level3`, or `boss`.
- `lastModifiedEpochMs`: Timestamp used by the UI.
- `completed`: Whether the game has been completed successfully.
- `tutorialCompleted`: Collection or set of completed tutorial IDs/keys.
- `player`: Nested object containing health, maximum health, gold, and other player state.
- `entities`: List or map representing world entity state needed for restoration.

### `SaveManager` (Persistence Layer)

`com.csse3200.game.files.SaveManager` handles disk I/O and save-slot management.

**Responsibilities:**

- `listAll()`: Enumerate available saves for the Load/Save UI.
- `get(slot)`: Read a specific save slot.
- `save(slot, saveFile)`: Persist a `SaveFile` to a slot.
- `delete(slot)`: Delete a save slot.
- `SLOT_COUNT`: Define the number of available save slots.

**Behaviour:**

- Slots are indexed from `0` to `SLOT_COUNT - 1`.
- When a save is written, `lastModifiedEpochMs` is typically refreshed to the current time.
- `listAll()` returns an array of `SaveFile` objects, with `null` entries representing empty slots.
- The UI treats `null` entries as empty slots.
- Storage is filesystem-based under the game's save directory, managed by the game's file service.
- File paths are scoped to individual save slots.

### `GdxGame` (Save Orchestration)

`com.csse3200.game.GdxGame` is the application entry point and central coordinator for the save/load lifecycle.

**Key methods:**

#### `autosave(String level, GameArea currentGameArea)`

- Captures the current state of the active game area and player.
- Builds or updates a `SaveFile`.
- Determines or uses the active save slot.
- Writes the save through `SaveManager.save()`.
- Called when a checkpoint is activated.

#### `markSaveCompleted()`

- Loads the active save or uses the current in-memory context.
- Sets `completed = true`.
- Persists the updated save.
- Called when the generic WIN event occurs or when Calypso is defeated.

#### `loadGame(int slot)`

- Reads the selected save through `SaveManager.get(slot)`.
- Stores the save as pending state, including `pendingPlayerState`, `pendingSaveFile`, and pending world/level context.
- Does not immediately mutate the world.
- Defers application until the appropriate gameplay screen and entities have been initialised.

#### `applyPendingSavePlayer(Entity player)`

Applies pending player state to the supplied player entity. This restores health, maximum health, gold, and other player fields captured in the save.

Called after the player entity exists.

#### `applyPendingSaveWorld(GameArea area, String level)`

Applies pending world/entity state to the specified game area and level.

The pending save must match the target level before world state is restored.

#### `restorePlayerState(Entity player)`

Restores or initialises player state from baseline or in-memory session state, complementing pending save restoration.

#### Active save slot

`getActiveSaveSlot()` and related tracking identify the active save slot, generally the last slot loaded or saved to. `markSaveCompleted()` uses the active slot when marking the current run as finished.

**Design note:** Deferring state application through pending fields avoids race conditions when the target game area, player entity, or assets have not yet been initialised after a screen or level transition.

### `GameSaveEventHandler` (Event Bus)

The save event handler is registered through `ServiceLocator.registerGameSaveEventHandler(...)`.

**Events:**

- `autosave`: Fired by areas or checkpoints to request an autosave.

The event does not carry heavy state arguments in the current wiring. Instead, `LevelsGameScreen` listens for the event and calls `game.autosave(level, currentGameArea)` using its current level and game-area context.

This keeps the event lightweight and avoids serialising game state through the event system.

**Registration:**

`LevelsGameScreen` registers a new event handler instance for saves, scoped to that screen's context. Checkpoints and areas forward autosave requests through this dispatcher.

### `LevelsGameScreen` (Wiring and Autosave)

## Data Structure

`SaveFile` is the JSON root. A new game writes a file with `player = null`; the first checkpoint fills it.

```json
{
  "slotIndex": 0,
  "lastModifiedEpochMs": 1760000000000,
  "completed": false,
  "tutorialCompleted": false,
  "tutorialsAccepted": true,
  "currentLevel": "level2",
  "player": {
    "health": 8,
    "maxHealth": 10,
    "gold": 14,
    "slotCount": 12,
    "inventory": [
      { "index": 0, "itemType": "FIRE_ARROW", "quantity": 3 }
    ],
    "discoveredItems": ["FIRE_ARROW"]
  },
  "activatedCheckpoints": [
    { "x": 8, "y": 40 }
  ]
}
```

| Field | Meaning |
|---|---|
| `slotIndex` | Slot this save occupies, `0..2`. Corrected by `SaveManager.write`. |
| `lastModifiedEpochMs` | Timestamp shown by the save-select screen. |
| `completed` | Set when the run is finished. Never cleared by a later autosave. |
| `tutorialCompleted` | Whether `tut1` has been completed for this save. |
| `tutorialsAccepted` | False once the player declines `tut0`; defaults to true for old saves. |
| `currentLevel` | `level1`, `level2`, `level3`, or `boss`. |
| `player` | `null` before the first checkpoint; otherwise captured stats, inventory, and dictionary. |
| `activatedCheckpoints` | Checkpoints already lit in the current level. |

## Save Flows

**Checkpoint autosave**

```text
CheckpointComponent.activate()
  -> GameArea.onCheckpointActivated(position)
    -> GameSaveEventHandler.trigger("autosave")
      -> LevelsGameScreen listener
        -> GdxGame.autosave(level, currentGameArea)
          -> SaveManager.capture(slot, level, player, activeCheckpoints)
            -> SaveManager.write(slot, save)
```

`capture()` preserves the previous `completed`, `tutorialCompleted`, and `tutorialsAccepted` flags. `GdxGame.autosave()` also writes the current session's tutorial flags.

**Completion**

```text
gameEnd event with GameEndState.WIN
  -> LevelsGameScreen marks the active save completed

Calypso defeated
  -> LevelsGameScreen.onBossDefeated()
    -> GdxGame.markSaveCompleted()
    -> cutscene6 -> ThankYouScreen -> main menu
```

## Load Flows

```text
LoadSaveDisplay row click
  -> LoadSaveActions.onLoad(slot)
    -> GdxGame.loadSave(slot)
      -> SaveManager.read(slot)
      -> save held in GdxGame.pendingSave
      -> transitionTo(levelScreenType(save.currentLevel))
        -> LevelsGameScreen constructor
          -> applyPendingSavePlayer(player)
          -> applyPendingSaveWorld(area, level) when the level matches
```

For levels 2 and 3 the screen starts on level 1 and queues an area swap. The pending save is applied again after the new area is created. `applyPendingSaveWorld()` restores every saved checkpoint and then calls `area.respawn()` so the player starts at the last one. A save without checkpoints keeps the level's own spawn point.

`applyPendingSavePlayer()` applies health, max health, gold, inventory contents, inventory slot count, and discovered item-dictionary entries. It is a no-op for a new game or a save with `player == null`.

## Tutorial Completion Tracking

Tutorial persistence is **two booleans**, not a set of tutorial IDs:

- `tutorialCompleted` — `tut1` has been finished.
- `tutorialsAccepted` — the player has not declined `tut0`.

`GdxGame.markTutorialCompleted()`, `acceptTutorials()`, and `declineTutorials()` update the in-memory flags and write the active slot immediately. Checkpoint and region tutorials are only guarded once per session by `shownCheckpointTutorials` / `shownRegionTutorials`; they are not individually persisted.

## Event Flow Reference

| Event | Trigger | Listener | Effect |
|---|---|---|---|
| `autosave` | Checkpoint activation via `GameArea` | `LevelsGameScreen` | Calls `GdxGame.autosave(level, area)`. |
| `checkpointActivated` | `CheckpointComponent.activate()` | `GameArea` | Triggers autosave and the checkpoint-tutorial callback. |
| `gameEnd` (WIN) | Win condition / terminal `win` | `LevelsGameScreen` | Marks the active save completed. |
| `gameEnd` (LOSE) | Player death / terminal `lose` | `GameEndDisplay` | Shows the game-over panel. |

## File Storage and Slots

- `SaveManager.SLOT_COUNT == 3`.
- Files live at `DECO2800Game/saves/slot_0.json`, `slot_1.json`, `slot_2.json` under the user's home directory (`Location.EXTERNAL`).
- `listAll()` always returns an array of exactly three entries; an empty or unreadable slot is `null`.
- `write()` stamps `slotIndex` and `lastModifiedEpochMs`.
- `findEmptySlot()` returns the first `null` slot or `-1`.
- `delete()` removes the file; deleting an empty slot is a no-op.
- `newGameSave(slot)` creates the initial level-1 save.
- `capture(slot, level, player, checkpoints)` builds a checkpoint save.

## Error Handling

- Missing or corrupt save file: `read()` returns `null`; the UI treats it as an empty slot.
- Unknown saved level: `GdxGame.loadSave()` falls back to `level1`.
- Empty slot selected: `loadSave()` logs and returns without changing screens.
- Autosave failure: `GdxGame.autosave()` catches `RuntimeException` and logs it; the game keeps running.
- Completion without an active slot: `markSaveCompleted()` is a no-op.
- Unknown saved item names are logged and skipped by `SaveFile.resolveItemType()`.

## Testing

```bash
./gradlew :core:test \
  --tests "com.csse3200.game.files.SaveManagerTest" \
  --tests "com.csse3200.game.GdxGameSaveTest" \
  --tests "com.csse3200.game.components.mainmenu.LoadSaveActionsTest" \
  --tests "com.csse3200.game.screens.LoadSaveScreenTest"
```

Current automated coverage:

| Class | Tests |
|---|---:|
| `SaveManagerTest` | 12 |
| `GdxGameSaveTest` | 7 |
| `LoadSaveActionsTest` | 3 |
| `LoadSaveScreenTest` | 1 |

## Design Notes

- **Pending save:** loading never mutates the world immediately; it stages the file until the player and target area exist. This avoids race conditions during screen/area transitions.
- **Preserved flags:** autosaving after a win must not clear `completed`; autosaving after a tutorial must not replay or re-enable prompts.
- **`player == null`:** intentionally means "new game, use the level's defaults", not "corrupt save".
- **Active slot:** `getActiveSaveSlot()` is the slot used by `autosave()` and `markSaveCompleted()`. It is `-1` in sandbox/test contexts with no save.
- **`restorePlayerState()` is different:** it restores the in-memory `PlayerSnapshot` used across screen transitions, not the persistent `SaveFile`.

## Appendix: Mermaid Diagrams

```mermaid
sequenceDiagram
    participant CP as CheckpointComponent
    participant GA as GameArea
    participant EH as GameSaveEventHandler
    participant LS as LevelsGameScreen
    participant G as GdxGame
    participant SM as SaveManager
    participant Disk as slot_n.json

    CP->>GA: checkpointActivated(position)
    GA->>EH: trigger("autosave")
    EH->>LS: autosave listener
    LS->>G: autosave(level, area)
    G->>SM: capture(...)
    SM->>Disk: write(slot, save)
```
