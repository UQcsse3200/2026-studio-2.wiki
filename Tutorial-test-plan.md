# Tutorial Test Plan

## 1. Scope

`TutorialConfig`, `TutorialStepConfig`, `TutorialFactory`, `TutorialComponent`, `TutorialCommand`, checkpoint triggers, region triggers, auto-dismiss, portraits, and persistence.

## 2. Automated tests

```bash
./gradlew :core:test \
  --tests "com.csse3200.game.components.TutorialComponentTest" \
  --tests "com.csse3200.game.entities.configs.TutorialConfigTest" \
  --tests "com.csse3200.game.entities.factories.TutorialFactoryTest" \
  --tests "com.csse3200.game.ui.terminal.commands.TutorialCommandTest"
```

| # | Case | Expected |
|---|---|---|
| T1 | Missing `steps` | Config rejected. |
| T2 | Step count ≠ page count | Config rejected. |
| T3 | Unknown key name | Config rejected. |
| T4 | Unknown mouse button | Config rejected. |
| T5 | Step with no inputs | Config rejected. |
| T6 | Negative `autoDismissSeconds` | Config rejected. |
| T7 | Named config starts | `TutorialFactory.start("tut1")` returns a component. |
| T8 | Missing config | Returns `null`. |
| T9 | Completion callback | Runs only after the final step. |
| T10 | Auto-dismiss deadline | Passed through to the component. |
| T11 | `tutorial` with no args | Loads `tut1`. |
| T12 | Bare name / explicit path | Both resolve correctly. |
| T13 | Re-run command | Previous tutorial is disposed. |
| T14 | Wrong key | No advance. |
| T15 | Required two-key step | Advances only after both keys. |
| T16 | Mouse press / release | Correct step advances. |
| T17 | Terminal open | Input ignored. |
| T18 | `keyDown` return value | Always `false`. |
| T19 | `completionKeycode` | Reports Y/N for `tut0`. |
| T20 | Early dismissal | `onFinished` does not run. |

## 3. Manual checks

1. Start level 1: `tut0` appears after 3 seconds; Y starts `tut1`, N suppresses prompts.
2. Finish `tut1`; reload; it does not auto-play again.
3. Reach each checkpoint in levels 1–3; the mapped tutorial plays once.
4. Stand on level 2's arena ledge; `tut2` plays once.
5. Trigger Calypso's phase change; `tut15` plays once.
6. Let an auto-dismiss tutorial time out; it closes without firing the completion callback.
7. Resize the window; the portrait and bottom-left box stay readable.

## 4. Pass criteria

- T1–T20 pass.
- Manual checks 1–7 pass.
- No new `:core:test` failures.

---

## 3. Game End — the page is from sprint 1 (P1)

### What is wrong

| Wiki says | Code does |
|---|---|
| Result text uses `TypewriterEffect` | Uses `TextBoxComponent` with `charsPerSecond`; `TypewriterEffect` is gone. |
| Restart is a placeholder that only logs | `GameEndActions` calls the restart handler; `LevelsGameScreen` respawns at the last checkpoint with a 2-heart penalty. |
| Buttons are Restart, Main Menu, Exit Desktop | Events are `restart`, `mainMenu`, `exitGame` (not `exitDesktop`). |
| Title is `YOU WIN!` / `GAME OVER!` | Constructor uses those strings, but `setState()` rewrites the visible label to `Victory!` / `Defeat!`. |
| No mention of completion | A WIN event marks the active save completed. Boss defeat uses a separate `cutscene6` path. |
| No mention of backdrop/music | The panel captures a blurred gameplay frame, stops gameplay music, and plays win/lose music. |
