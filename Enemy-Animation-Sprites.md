# Enemy Animation

Part of the Enemies feature. Ticket: [New Enemy Sprites](#358).

## Overview
Enemies are drawn with an `AnimationRenderComponent` backed by a libGDX texture atlas. `EnemyAnimationController` chooses the animation from the enemy's state. This page covers the atlas format, how each enemy is sized and animated, and how to add animations for a new enemy.

## Atlas format
Each enemy has a `.atlas` file and a png sheet in `assets/images/enemies/`.