# Introduction
**Cyclops Timing Minigame** is a minigame where the player attempts a timing bar minigame to move between statues (safe area) to hide from a cyclops monster.

## Key Components
- **TimingBarLogic**: The logic that moves a marker back and forward along a bar.
- **TimingBarDisplay**: The display for the TimingBarLogic that creates a UI object of the timing bar and the sweeping marker
- **BlankTransitionScreen**: A transition screen (UI component) for hiding the current screen while transitioning actions take place.
- **CyclopsMinigameActions**: Creates the event listeners for the minigame display to exit from the screen
- **CyclopsMinigameDisplay**: The UI for exiting the minigame (button shows in top-right corner) to minigame select screen
- **CyclopsMinigameLogic**: Game logic for minigame. Handles showing and running timing bar minigame and moving the player to next location

## Implementation

### Timing Bar Logic
The timing bar logic class is implemented to have the marker sweep across a bar between 0.0 and 1.0. So the movement can be displayed to a determined scale easily.

To initialise the TimingBarLogic.class you pass in a `scoringAreaWidth` which is a percentage (%) of the bar to fill with a scoring zone.

The marker gets moved every `update()` call. Which must be called manually

Stopping and starting the marker is called by `stopMarker()` and `startMarker()`

To check whether the marker is within the scoring area `checkHit()` returns a boolean value

### TODO

