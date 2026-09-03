# Introduction
**Cyclops Timing Minigame** is a minigame where the player attempts a timing bar minigame to move between statues (safe area) to hide from a cyclops monster.

## Key Components
- **TimingBarLogic**: The logic that moves a marker back and forward along a bar.
- **BlankTransitionScreen**: A transition screen (UI component) for hiding the current screen while transitioning actions take place.
- **CyclopsMinigameLogic**: Game logic for minigame. Handles showing and running timing bar minigame and moving the player to next location
- **CyclopsMinigameArea**: Game area to load the map components (floor, player, statues) and loads and starts the minigame.

## Usage

### Loading Cyclops Minigame Area
To create and load the Cyclops Minigame Area, call the following code from a screen.

```Java
CameraComponent camera = renderer.getCamera();
TerrainFactory terrainFactory = new TerrainFactory(render.getCamera());

CyclopsMinigameArea minigame = new CyclopsMinigameArea(camera, terrainFactory);
minigame.create();
```

on create, the minigame handles loading assets, spawning terrain and obstacles, and immediately starts the minigame logic at the end of the create method.


## Implementation



## UML Diagram

## Assets

## Testing
Unit testing for the Timing Bar display and logic components has been added.
For testing the minigame logic. No current tests, only play testing available.
