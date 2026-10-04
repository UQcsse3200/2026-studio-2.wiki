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

### Loading the Cyclops Minigame
Loading the cyclops minigame involves switching to the minigame screen.

```Java
game.setScreen(GdxGame.ScreenType.CYCLOPS_MINIGAME);
/* Where game :  GdxGame */
```

Alternatively,

The cyclops minigame can be loaded and switched to by triggering the `load` command from the CyclopsMinigameEventHandler, which is retrieved via `ServiceLocator.getCyclopsMinigameEventHandler()`. Then `trigger("load")`.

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


# Implementation Specifics and UML Diagram



# CyclopsMinigameEventHandler
The CyclopsMinigameEventHandler is designed to handle the loading of the cyclops minigame from anywhere in the LibGDX game, as well as handle any dev commands implemented into the minigame logic.


# Assets & Sound Effects
Game Area:
- "sounds/minigames/cyclops/cave_background_noise.mp3"
- "images/Greek Statues Pack I/Brute.png"

Minigame Logic:
- "sounds/walkingSounds/walkingSound.mp3"
- "sounds/minigames/cyclops/marker-hit.ogg"
- "sounds/minigames/cyclops/marker-miss.ogg"

# Class Diagrams of Components
#### TimingBarLogic
The logic that moves a marker back and forward along a bar
```mermaid
classDiagram
    class TimingBarLogic {
        %% Attributes %%
        -float barStart
        -float barWidth
        -float scoringAreaSize
        -float markerSpeed
        -int direction
        -float markerX
        -float greenStart
        -float greenEnd
        -boolean isStopped
        %% Methods %%
        +TimingBarLogic(float) TimingBarLogic
        +getMarkerX() float
        +getScoringAreaSize() float
        +changeScoringAreaWidth(float) void
        +update(float) void
        +stopMarker() void
        +startMarker() void
        +resetMarker() void
        +checkHit() boolean
    }
```

#### TimingBarDisplay
The display element that shows the timing bar
```mermaid
classDiagram
    class TimingBarDisplay {
        %% Attributes %%
        ~float MARKER_WIDTH
        ~float BAR_WIDTH
        ~float BAR_HEIGHT
        -Color MARKER_COLOR
        -Color SCORING_COLOR
        -Color BACKGROUND_COLOR
        -Color BORDER_COLOR
        -TimingBarLogic logic
        -Texture blankTexture
        ~Table table
        ~Image marker
        -boolean visible
        %% Methods %%
        +TimingBarDisplay(TimingBarLogic) TimingBarDisplay
        +setVisible(boolean) void
        +isVisible() boolean
        +create() void
        +update() void
        #draw(SpriteBatch) void
        +dispose() void
    }
```

#### CyclopsMinigameLogic
Game logic for minigame. Handles showing and running timing bar minigame and moving the player to next location
```mermaid
classDiagram
    class CyclopsMinigameLogic {
        %% Attributes %%
        
        %% Methods %%
        +CyclopsMinigameLogic(TimingBarLogic, TimingBarDisplay, TerrainComponent, Entity) CyclopsMinigameLogic
        +setWinLocation(GridPoint2) void
        +setLossLocations(List~GridPoint2~) void
        +setSafeLocations(List~GridPoint2~) void
        +areNextSafeLocations() boolean
        ~getWinLocation() GridPoint2
        ~getLossLocations() List~GridPoint2~
        ~getSafeLocations() List~GridPoint2~
        -movePlayer(GridPoint2) void
        -moveToNextLocation(boolean) void
        ~timingSuccess() void
        ~timingFailure() void
        -stopPressed() boolean
        -loadSounds() void
        -playWalkingSound() void
        -stopWalkingSound() void
        -playMarkerHitSound() void
        -stopMarkerHitSound() void
        -playMarkerMissSound() void
        -soptMarkerMissSound() void
        ~playCorrectMarkerSound() void
        ~changeState(State) void
        ~elapsed(float) boolean
        -handleTimingOutcome() void
        -handlePlaying(float) void
        +startMinigame() void
        +stopMinigame() void
        +restartMinigame() void
        +create() void
        +update() void
        +dispose() void
    }
```

#### CyclopsMinigameArea
Game area to load the map components (floor, player, statues) and loads and starts the minigame.

#### BlankTransitionScreenCover
A transition screen element for hiding the current screen while transitioning actions take place.

