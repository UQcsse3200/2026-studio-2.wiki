
# Saving Framework Test Plan

## 1. Scope

`SaveFile`, `SaveManager`, `GdxGame` save/load orchestration, `LoadSaveScreen`/`LoadSaveDisplay`/`LoadSaveActions`, checkpoint autosave, tutorial flags, and completion marking.

## 2. Automated tests

```bash
./gradlew :core:test \
  --tests "com.csse3200.game.files.SaveManagerTest" \
  --tests "com.csse3200.game.GdxGameSaveTest" \
  --tests "com.csse3200.game.components.mainmenu.LoadSaveActionsTest" \
  --tests "com.csse3200.game.screens.LoadSaveScreenTest"
```

| # | Case | Expected |
|---|---|---|
| S1 | No save files exist | `listAll()` returns three `null` entries. |
| S2 | Write then read a slot | All fields round-trip; slot and timestamp are stamped. |
| S3 | Read a corrupt file | Returns `null`, no crash. |
| S4 | Find first empty slot | Returns the first empty index, or `-1` when full. |
| S5 | Delete a filled slot | File is removed; later reads return `null`. |
| S6 | Capture player + checkpoints | Health, max health, gold, inventory, and checkpoint positions are stored. |
| S7 | Capture after completion | `completed` survives the new autosave. |
| S8 | Capture after tutorial completion | `tutorialCompleted` survives. |
| S9 | Capture after declining prompts | `tutorialsAccepted == false` survives. |
| S10 | Load a pre-offer save | `tutorialsAccepted` defaults to true. |
| S11 | Apply player state | Health, gold, inventory, slot count, and dictionary are restored. |
| S12 | Saved health is zero or negative | Restored health is clamped to at least 1. |
| S13 | Start a new game with an empty slot | A new level-1 save is written and the intro flow starts. |
| S14 | Start a new game with all slots full | The save-select screen is shown instead. |
| S15 | Load a save for another level | State is applied once, after that level's area is created. |
| S16 | Load a checkpointless save | Level spawn is kept; no forced respawn. |
| S17 | Load an unknown level | Falls back to level 1. |
| S18 | Load an empty slot | No screen change. |
| S19 | Tutorial choice per slot | Accept/decline is persisted only for the active slot. |
| S20 | Load/save UI actions | Load, delete, and back trigger the correct events. |

## 3. Manual checks

1. Start with three empty slots: Play creates slot 1 and starts the intro.
2. Reach a checkpoint, quit, relaunch, Continue: health, gold, inventory, and lit checkpoints match.
3. Delete a slot: the row becomes empty and Play can use it again.
4. Fill all three slots: Play opens the save-select screen.
5. Decline `tut0`, reload: no tutorial prompts auto-play.
6. Defeat Calypso: the save shows `Completed`, and reloading keeps that flag.

## 4. Pass criteria

- S1–S20 pass.
- Manual checks 1–6 pass.
- `:core:test` has no new failures.

---

## 2. Tutorials — the page documents a deleted file (P0)

### What is wrong

`Tutorial.md` says the movement tutorial is command-only, uses `configs/tutorial.json`, and has three pages: A+D, SPACE, SHIFT. That file no longer exists. The current game has `tut0` through `tut15`, a factory, validation, checkpoint triggers, region triggers, auto-dismiss, portraits, acceptance/decline, and persistence.

`Tutorial-test-plan.md` is equally old: it tests only the command path and `TextBoxComponentTest`, and misses `TutorialComponentTest`, `TutorialConfigTest`, `TutorialFactoryTest`, and `TutorialCommandTest`.

### PASTE — replace `Tutorial`

# Tutorials

## Overview

Tutorials are config-driven, non-blocking textbox sequences. Each page has one input step. Completing a step reveals the page and advances; completing the last step dismisses the box and runs the completion callback. The component never consumes input, so the player can move, jump, fall, or die while a tutorial is on screen.

## Runtime pieces

| Piece | File | Role |
|---|---|---|
| `TutorialFactory` | `entities/factories/TutorialFactory.java` | Loads `configs/tut<n>.json`, validates it, builds the textbox and component. |
| `TutorialComponent` | `components/TutorialComponent.java` | Priority-6 input observer; advances steps; never returns `true`. |
| `TutorialConfig` | `entities/configs/TutorialConfig.java` | `TextConfig` plus `steps` and `autoDismissSeconds`. |
| `TutorialStepConfig` | `entities/configs/TutorialStepConfig.java` | Resolves key/mouse names into libGDX codes. |
| `TutorialCommand` | `ui/terminal/commands/TutorialCommand.java` | Debug command; defaults to `tut1`. |
| `RegionTutorialConfig` | `areas/terrain/configs/RegionTutorialConfig.java` | A tile region that starts a tutorial when the player stands inside it. |

## Trigger paths

| Trigger | Tutorial | Condition |
|---|---|---|
| Level 1 auto-start | `tut0` | 3 seconds after spawning, if `tut1` is not completed and prompts are accepted. |
| `tut0` choice | `tut1` on Y | Y accepts prompts and starts the movement tutorial; N declines prompts for this save. |
| Level 1 checkpoint `(16, 5)` | `tut5` | First checkpoint. |
| Level 1 checkpoint `(19, 17)` | `tut6` | Second checkpoint. |
| Level 2 checkpoint `(8, 40)` | `tut3` | Potion refresher. |
| Level 2 checkpoint `(11, 24)` | `tut7` | Encouragement. |
| Level 2 checkpoint `(6, 9)` | `tut8` | Mechanism warning. |
| Level 2 checkpoint `(38, 28)` | `tut9` | Bow reminder. |
| Level 2 region `(28.5, 22.5)`–`(32, 24)` | `tut2` | Grapple lesson on the arena ledge. |
| Level 3 checkpoint `(10, 6)` | `tut10` | Calypso dialogue. |
| Level 3 checkpoint `(16, 37)` | `tut11` | Calypso dialogue. |
| Level 3 checkpoint `(16, 68)` | `tut12` | Calypso dialogue. |
| Level 3 checkpoint `(13, 85)` | `tut13` | Calypso dialogue. |
| Level 3 checkpoint `(13, 98)` | `tut14` | Calypso dialogue. |
| Boss phase change | `tut15` | Once per fight, as Calypso begins phase 2. |
| Terminal | Any `tut<n>` | `tutorial`, `tutorial tut2`, or an explicit config path. Bypasses the acceptance gate. |

## Config format

```json
{
  "xPos": 20,
  "yPos": 150,
  "pages": [
    "Walk around using A and D.",
    "Jump with SPACE."
  ],
  "portraitPaths": [
    "images/portraits/calyspoWorried.jpeg",
    "images/portraits/calypsoEncouraging.jpeg"
  ],
  "steps": [
    { "keys": ["A", "D"], "requireAll": true },
    { "keys": ["SPACE"] }
  ],
  "autoDismissSeconds": 0
}
```

One step is required per page. `validateSteps()` rejects missing steps, count mismatches, empty steps, unknown key names, unknown mouse buttons, and negative auto-dismiss values.

## Step semantics

- `keys`: names from `com.badlogic.gdx.Input.Keys`, e.g. `SPACE`, `SHIFT_LEFT`, `TAB`.
- `mouse`: button names `LEFT`, `RIGHT`, `MIDDLE`, counted on press.
- `mouseUp`: same names, counted on release.
- `requireAll: false` (default): any listed input completes the step.
- `requireAll: true`: every listed key/button must be seen.
- Completing a step calls `revealCurrentPage()` then `advance()`.
- The final step dismisses the box and calls the optional `onFinished`.
- `autoDismissSeconds > 0` closes the box after the deadline without calling `onFinished`.
- `TutorialComponent` priority is 6, above the player's 5. It always returns `false`, so input still reaches the player.
- Input is ignored while any terminal is open (`Terminal.isAnyOpen()`).

## Persistence

Two booleans are stored per save slot:

- `tutorialCompleted` — set when `tut1` is completed.
- `tutorialsAccepted` — false after the player declines `tut0`.

Checkpoint and region tutorials run at most once per session (`shownCheckpointTutorials`, `shownRegionTutorials`); they are not individually persisted.

## Adding a tutorial

1. Create `assets/configs/tutN.json` with one step per page.
2. Add portrait assets under `images/portraits/`.
3. Wire a trigger:
   - checkpoint: add to the level config's `checkpointTutorials`
   - region: add a `RegionTutorialConfig`
   - boss phase: use `LevelsGameScreen.BOSS_PHASE_TUTORIAL`
4. Add tests for the config and the trigger.

## Debug command

```text
tutorial                 # starts configs/tut1.json
tutorial tut2            # starts configs/tut2.json
tutorial configs/foo.json
```

Re-running the command disposes the previous tutorial and starts fresh.

## Tests

```bash
./gradlew :core:test \
  --tests "com.csse3200.game.components.TutorialComponentTest" \
  --tests "com.csse3200.game.entities.configs.TutorialConfigTest" \
  --tests "com.csse3200.game.entities.factories.TutorialFactoryTest" \
  --tests "com.csse3200.game.ui.terminal.commands.TutorialCommandTest"
```
