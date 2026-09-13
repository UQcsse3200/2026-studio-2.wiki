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


### Creating the Minigame Logic
```Java
public CyclopsMinigame(
    TimingBarLogic logic,
    TimingBarDisplay display,
    TerrainComponent terrain,
    Entity player
)
```
The cyclops minigame logic relies on 4 classes:
1. TimingBarLogic: The logic behind the sweeping marker
2. TimingBarDisplay: The display of the timing bar
3. TerrainComponent: The terrain that the cyclops minigame is being called in. (e.g `TerrainComponent terrain = terrainFactory.createTerrain(TerrainFactory.TerrainType.CYCLOPS_ROOM`)
4. Entity: The player entity

The terrain component is necessary as the cyclops minigame logic handles moving the player between safe / loss locations. Both of which are given through calls to: `setWinLocation(Gridpoint2)`, `setLossLocations(List<Gridpoint2>)`, `setSafeLocations(List<Gridpoint2>)`

## Implementation

The cyclops minigame logic is implemented as a state machine with 3 states, `STOPPED, PLAYING, GAME_OVER`. And utilizes LibGDX's Timer class to schedule changes within the logic. Once the `startMinigame()` function is called the cyclops minigame is self-sustaining and needs no extra function calls from outside the class.

## UML Diagram

## Assets
- "sounds/walkingSounds/walkingSound.mp3"

## Events
A CyclopsMinigameEventHandler was added to the services, created by the CyclopsMinigameRoomScreen. The events added are:
- `"startMinigame"`
- `restartMinigame`
- `timingSuccess`
- `timingFailure`
- `showTimingBar`
- `hideTimingBar`

## Testing
Unit tests for the TimingBarLogic class are existing.

Testing for the CyclopsMinigameLogic class is done visually. By opening the minigame and visually identifying whether the player moves to the next statue on a successful timing bar stop, or between statues on an unsuccessful stop.
