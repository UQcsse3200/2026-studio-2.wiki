# Introduction
**Cyclops Timing Minigame** is a minigame where the player attempts a timing bar minigame to move between statues (safe area) to hide from a cyclops monster.

## Key Components
- **TimingBarLogic**: The logic that moves a marker back and forward along a bar.
- **BlankTransitionScreen**: A transition screen (UI component) for hiding the current screen while transitioning actions take place.
- **CyclopsMinigameLogic**: Game logic for minigame. Handles showing and running timing bar minigame and moving the player to next location
- **CyclopsMinigameArea**: Game area to load the map components (floor, player, statues) and loads and starts the minigame.

## Usage

### Loading the Cyclops Minigame
Loading the cyclops minigame involves switching to the minigame screen.

```Java
game.setScreen(GdxGame.ScreenType.CYCLOPS_MINIGAME);
/* Where game :  GdxGame */
```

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

### Diagrams

#### Cyclops Logic State Machine

## Assets
- "sounds/minigames/cyclops/cave_background_noise.mp3"
- "sounds/walkingSounds/walkingSound.mp3"
- "sounds/minigames/cyclops/marker-hit.ogg"
- "sounds/minigames/cyclops/marker-miss.ogg"

## Events
### CyclopsMinigameEventHandler
CyclopsMinigameEventHandler can be registered via
```Java
ServiceLocator.registerCyclopsMinigameEventHandler(new EventHandler());
```
The triggerable events associated with this handler are:
- `start` - start the minigame
- `restart` - resets player to first statue location and starts minigame
- `success` - moves the player forward to the next statue or final win position
- `failure` - moves the player to the next loss location
- `showBar` - shows the timing bar display and starts the marker
- `hideBar` - hides the timing bar display and stops the marker

### Terminal Commands
Terminal commands for the CyclopsMinigame are added to a terminal component via:
```Java
Terminal terminal = new Terminal();
terminal.addCommand("cyclopsStart", new CyclopsStartCommand());
terminal.addCommand("cyclopsStop", new CyclopsStopCommand());
terminal.addCommand("cyclopsRestart", new CyclopsRestartCommand());
terminal.addCommand("cyclopsSuccess", new CyclopsSuccessCommand());
terminal.addCommand("cyclopsFailure", new CyclopsFailureCommand());
terminal.addCommand("cyclopsShowBar", new CyclopsShowBarCommand());
terminal.addCommand("cyclopsHideBar", new CyclopsHideBarCommand());
```
The above commands have the same functionality described in the above CyclopsMinigameEventHandler.

## Testing Plan
Unit tests for the TimingBarLogic class are existing.

Testing for sound effects, transition screen appearing between timing bar hits and moving is all done manually / visually. There are tests checking that the player moves to the next location depending on timing minigame outcome.