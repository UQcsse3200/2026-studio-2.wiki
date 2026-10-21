Below is a draft wiki page you can paste into the wiki without submitting it. I’ve based it on the current implementation plus the latest Sprint 4 UI lighting work in the `sprint-4-ui-team-features` PR.

# Lighting Engine

## Overview

The lighting system is built around Box2D Light’s `RayHandler` and is integrated into the game through a small service layer and entity components.

The current architecture is:

- `LightingService` exposes the active `LightingEngine`
- `LightingEngine` owns the `RayHandler` and manages global lighting state
- `PointLightComponent` attaches a light to an entity
- `LightFactory` creates simple point light entities
- `BaseGameScreen` initialises lighting when a level screen is created

This makes the lighting system easy to access globally while still keeping the actual rendering logic behind the engine.

## Core classes

### LightingService

`LightingService` is the global access point for the lighting engine. It stores a single `LightingEngine` instance and allows systems to fetch it from `ServiceLocator`.

Current behaviour:
- Constructor accepts a `CameraComponent` and a `World`
- Creates a new `LightingEngine(camera, world)`
- Provides `getEngine()`

This is used during level/screen setup to register the lighting system once per game screen.

### LightingEngine

`LightingEngine` wraps the Box2D Light `RayHandler` and handles the rendering pass.

Current settings:
- `ambientLight = 0.9f`
- `rayHandler.setBlur(true)`
- `rayHandler.setBlurNum(LightingDefaults.BLUR_NUM)`

Key methods:
- `getRayHandler()`
- `setAmbientLight(float ambientLight)`
- `render()`
- `dispose()`

Render flow:
- `rayHandler.setCombinedMatrix(camera.getProjectionMatrix())`
- `rayHandler.updateAndRender()`

This means the engine uses the camera projection each frame so lights remain aligned with the world and camera.

### LightingDefaults

The default values live in `LightingDefaults`:

- `BLUR_NUM = 3`
- `RAYS = 128`
- `DIST = 4f`

These values are used to create consistent point lights unless a specific light is configured differently.

### PointLightComponent

This is the actual entity-level light component. It wraps a `box2dLight.PointLight` and keeps it synced to the parent entity.

Current behaviour:
- Creates a `PointLight` with:
  - ray count
  - colour
  - radius/distance
  - entity position
- Applies light softness and disables x-ray rendering
- Sets a contact filter:
  - category bits = `-1`
  - mask bits = `~(PhysicsLayer.DEFAULT | PhysicsLayer.CHARACTER)`
  - group index = `0`

This means the light can pass through default-world collisions and character colliders, while still keeping the rest of the lighting behaviour consistent with the game’s current collision assumptions.

It also:
- updates the light’s position to match the entity’s center
- supports activation toggling via `setActive(boolean)`
- supports dynamic color and distance changes

### LightFactory

The factory is a simple utility for creating point light entities from the global lighting service.

Current behaviour:
- Gets the active `RayHandler` from `ServiceLocator.getLightingService()`
- Throws if the lighting service/engine is not registered
- Creates a new `Entity`
- Adds a `PointLightComponent` with the default values

This is used for creating reusable light entities like torches or debug lights.

## Integration points

### Screen setup

`BaseGameScreen` creates the lighting engine as part of the shared screen setup. The flow is:

- create renderer
- create physics world
- create camera
- create `LightingService(camera, world)`
- register it in `ServiceLocator`
- store it as the screen’s lighting engine

This makes lighting available to all entities and systems in the current game area.

### Rendering flow

The renderer integrates lighting by calling:

- normal render pass
- then the lighting engine render pass if lit rendering is enabled

This allows world objects, effects, and light rendering to be layered correctly.

### Weather / darkness effects

The lighting system is also part of the game’s atmosphere and readability. The render system uses lighting-related state for:
- darkness adjustments
- background light changes
- weather effects

This is especially relevant for the Sprint 4 UI PR, which mentions lighting improvements for glare, performance, and atmosphere.

## Planned usage guidance

When adding a new light-emitting object:
- create the entity
- attach `PointLightComponent`
- ensure `LightingService` has been set up
- keep the light’s position relative to the entity center
- adjust distance/color only when needed
- avoid keeping light objects alive beyond the entity lifecycle

## Diagrams
<img width="500" height="500" alt="LightingEngine_addPointLight" src="https://github.com/user-attachments/assets/49c8cd1a-127f-4743-b3ac-83bce620b331" />
<img width="500" height="500" alt="LightingEngine_addPointLight" src="https://github.com/user-attachments/assets/8be71bf2-d49b-4eee-9272-654f495cd23f" />
<img width="500" height="500" alt="LightingEngine_calculateTargets" src="https://github.com/user-attachments/assets/fdaf7653-7f99-4365-889c-cdb09dfe1fa1" />
<img width="500" height="500" alt="LightingEngine_calculateTargets" src="https://github.com/user-attachments/assets/967b03f3-fdf3-4ace-a409-438deea089bc" />
<img width="500" height="500" alt="LightingEngine_removePointLight" src="https://github.com/user-attachments/assets/d1e74c5c-117b-40a8-9e77-6ca34f6e209e" />
<img width="800" height="1800" alt="LightingEngine" src="https://github.com/user-attachments/assets/bbc61add-a2e5-43fb-a27e-ac6506bda60e" />
