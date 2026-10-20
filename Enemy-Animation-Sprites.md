# Enemy Animation

Part of the Enemies feature. Ticket: [New Enemy Sprites](#358).

## Overview
Enemies are drawn with an `AnimationRenderComponent` backed by a libGDX texture atlas. `EnemyAnimationController` chooses the animation from the enemy's state. This page covers the atlas format, how each enemy is sized and animated, and how to add animations for a new enemy.

## Atlas format
Each enemy has a `.atlas` file and a PNG sheet in `assets/images/enemies/`.

| Region | Purpose |
|---|---|
| `default` | Required. `scaleEntity()` fails without it. It points at the idle frame. |
| `walk` | Looping walk cycle, one region per frame, indexed from 0. |
| `idle` | A single frame. It points at the middle walk frame, so nothing is duplicated in the PNG. |
| `attack` / `sweep` / `hurt` / `laser` | Optional, one-shot animations, only for the enemies that use them. |

Notes:
- All frames of one enemy sit on the same canvas size, with the feet on a shared baseline and the body at a shared pivot. This stops the sprite jittering or shifting when it flips to face the player.
- Filtering is `Nearest,Nearest`, so pixel art stays sharp.
- Region names are global within an atlas file. Use the same names across enemies, but keep one `default` per file.