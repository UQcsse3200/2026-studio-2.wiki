# Introduction
**Cyclops Timing Minigame** is a minigame where the player attempts to move between statues (safe locations) to hide from a cyclops enemy. Before moving between statues the player attempts a timing minigame, that is a sweeping marker across a bar, where the player needs to stop the marker in the safe zone (green area).

## Key Components
These are the key components necessary for the cyclops timing minigame to run as a self sustaining minigame:

- TimingBarLogic: The logic that moves a marker back and forward along a bar

- TimingBarDisplay: The display element that shows the timing bar

- CyclopsMinigameLogic: Game logic for minigame. Handles showing and running timing bar minigame and moving the player to next location

- CyclopsMinigameArea: Game area to load the map components (floor, player, statues) and loads and starts the minigame.

- BlankTransitionScreenCover: A transition screen element for hiding the current screen while transitioning actions take place.


# Usage

## Loading the Cyclops Minigame

## How the Cyclops Minigame Area is Created


## Creating the Minigame Logic


# Implementation Specifics and UML Diagrams


# Assets & Sound Effects

---

# CyclopsMinigameEventHandler



