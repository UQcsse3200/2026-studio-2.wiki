
# Checkpoints, Respawn and Restart

## Activation

`CheckpointComponent` activates once when the player enters its tile range.

- It ignores a dead player, so a corpse pushed into a checkpoint cannot retarget the respawn point.
- Activation triggers `checkpointActivated(position)`.
- `GameArea.onCheckpointActivated()`:
  1. triggers the `autosave` event
  2. calls the screen's checkpoint listener, which may start a checkpoint-linked tutorial
- The torch swaps to its lit animation and the point light turns on.

## Respawn point

`GameArea.getRespawnPoint()` returns:

- the last active checkpoint in level-config order, or
- the level's `playerSpawn` when no checkpoint is active.

Falling below `y = -10` applies a 2-health penalty and triggers `respawnAtCheckpoint`. `RespawnComponent` teleports the player and discards any pending physics-helper request first, so a queued reposition cannot drag the player back to the death location.

## Restart after game over

`GameArea.restart()`:

1. resets level-specific hazards (`resetHazardState()`)
2. resolves the checkpoint spawn
3. re-enables the player
4. revives at `maxHealth - 2` (minimum 1)
5. queues the respawn
6. triggers `revive`

`LevelsGameScreen.restartAtCheckpoint()` calls this, hides the game-end panel, and resumes gameplay music.

## Level 3 special case

- `Level3GameArea.resetHazardState()` lowers the rising water to the checkpoint height.
- `requiresWorldResetOnDeath()` returns true before checkpoint 2 `(16, 37)`.
- In that case the screen queues a level-3 area swap, rebuilding one-shot triggers, spawners, and platforms. The player keeps its state and starts at the fresh area's spawn.

## Restoring a save

`GameArea.restoreCheckpoints(positions)` re-activates every saved checkpoint. `GdxGame.applyPendingSaveWorld()` then calls `area.respawn()` so the player starts at the last one. Checkpointless saves keep the level spawn.

## Tests

- `CheckpointComponentTest`
- `CheckpointConfigTest`
- `CheckpointLayoutTest`
- `GdxGameSaveTest`
- `SaveManagerTest`

Manual checks:

1. Activate a checkpoint, die, and confirm respawn at that checkpoint.
2. Fall off the map and confirm the 2-health penalty.
3. Restart from game over and confirm `maxHealth - 2`.
4. Die in level 3 before checkpoint 2 and confirm the world rebuild.
5. Reload a save with several checkpoints and confirm the last one is used.
