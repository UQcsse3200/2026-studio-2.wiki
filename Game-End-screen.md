
# Game End Screen

## Overview

`GameEndDisplay` is a modal panel shown over gameplay when the player wins or loses. It is built from a scroll panel, a result title, a typed result message, and three image buttons. It also captures a blurred screenshot of the gameplay frame behind the panel.

## States

`GameEndState` has two values:

```java
public enum GameEndState {
  WIN,
  LOSE
}
```

The constructor seeds the title as `YOU WIN!` / `GAME OVER!`. When the `gameEnd` event arrives, `setState()` rewrites the visible label to `Victory!` / `Defeat!` and updates the result message.

## Display

- The panel is centred and sized from its contents.
- The result message is a `TextBoxComponent` with a transparent background, 21 characters per second, and one page.
- The message box is created only when the game actually ends, not at screen load.
- It is anchored above the restart button, so wrapped text grows upward and never covers the buttons.
- A blurred screenshot is captured once per screen and placed behind the panel.
- Gameplay music stops; `Win_music.mp3` or `Death_music.ogg` plays.
- The top-right `MainGameExitDisplay` is hidden while the panel is visible.

## Actions

| Button | Event | Effect |
|---|---|---|
| Restart | `restart` | `GameEndActions` calls the restart handler, or falls back to level 1. |
| Exit to Main Menu | `mainMenu` | `GdxGame.setScreen(MAIN_MENU)`. |
| Exit to Desktop | `exitGame` | `GdxGame.exit()`. |

## Restart at checkpoint

`LevelsGameScreen` constructs `GameEndActions` with `this::restartAtCheckpoint`.

`restartAtCheckpoint()`:

1. Calls `currentGameArea.restart()`.
2. Revives the player at `maxHealth - 2` (minimum 1).
3. Resets level-specific hazards first (level 3 lowers the water).
4. Hides the game-end panel.
5. Resumes gameplay music.

For level 3 before checkpoint 2, `requiresWorldResetOnDeath()` returns true. The screen queues a level-3 area swap so one-shot triggers, spawners, and platforms return to their initial state. The player keeps its state and starts at the fresh area's spawn.

## Completion

- `LevelsGameScreen` listens for `gameEnd` with `GameEndState.WIN` and calls `game.markSaveCompleted()`.
- Boss defeat does **not** use `GameEndDisplay`. `LevelsGameScreen.onBossDefeated()` calls `markSaveCompleted()` and plays `cutscene6` to `MAIN_MENU`; `CutsceneScreen` then shows `ThankYouScreen` before the main menu.

## Testing

```bash
./gradlew :core:test \
  --tests "com.csse3200.game.ui.GameEndDisplayTest" \
  --tests "com.csse3200.game.ui.GameEndActionsTest"
```

Manual checks:

1. `win` terminal command: panel shows `Victory!`, win music, blurred backdrop.
2. `lose` terminal command: panel shows `Defeat!`, death music.
3. Die in level 1: Restart respawns at the last checkpoint with 2 fewer max hearts.
4. Die in level 3 before checkpoint 2: Restart rebuilds the level and starts at the fresh spawn.
5. Return to main menu and exit desktop work.
6. Defeat Calypso: save is marked completed and `cutscene6` plays.

## Dev commands

```text
win
lose
```

## Related classes

| Class | Responsibility |
|---|---|
| `GameEndDisplay` | Panel, backdrop, result message, music, visibility. |
| `GameEndActions` | Button events and restart fallback. |
| `GameEndState` | WIN / LOSE. |
| `TextBoxComponent` | Typed result message. |
| `LevelsGameScreen` | Death flow, checkpoint restart, completion marking, boss ending. |

