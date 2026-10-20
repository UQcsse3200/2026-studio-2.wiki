# Lighting Engine Test Plan

## Goal

Verify that the lighting engine:
- initialises correctly
- renders with the active camera
- stays synced to entities
- disposes safely
- does not break gameplay or rendering flow
- remains performant enough for gameplay scenes

## Test strategy

The current repo uses a combination of:
- unit tests
- render lifecycle tests
- factory/entity tests
- sandbox/integration checks
- manual playtesting

## Automated tests currently covering lighting

The project already includes several tests that indirectly validate the lighting design and service setup.

### 1. Base game screen lighting lifecycle
Covers:
- shared services initialisation
- lighting service creation
- lighting disposal ordering
- clearing of services after screen disposal

Key checks:
- `ServiceLocator.getLightingService()` is not null
- the lighting engine is stored on the screen
- the lighting ray handler is disposed after entities/assets are cleaned up
- services are cleared in the correct order

### 2. Renderer lighting render path
Covers:
- lit rendering calls the lighting engine render pass
- default render path still works
- GDX clear colour is restored before rendering

Key checks:
- `renderer.render(lighting)` triggers `lighting.render()`
- rendering still works even when GL is absent or temporarily null

### 3. Mock lighting registration
The test utilities register a mock `LightingEngine` and `RayHandler` so entity factories can be tested headlessly without actual rendering.

This is important because many entity factory tests require light-capable entities, but do not want to initialise a full visual rendering environment.

### 4. Sandbox rendering tests
Covers:
- sandbox screen setup
- lighting service exists during sandbox creation
- `RayHandler` is created and attached
- rendering and screen transitions still work

### 5. Factory tests for light-capable entities
A number of item/player/entity tests expect a valid lighting service to exist. These tests ensure the engine/service integration does not break the rest of the object factory system.

## Manual test checklist

Use the following checklist during playtests.

### Scene setup
- Start a level with multiple light sources
- Confirm the game starts with ambient lighting applied
- Confirm light sources remain visible at normal camera positions

### Entity sync
- Move an entity with a light attached
- Confirm the light stays centered on the entity
- Confirm the light updates correctly when the entity teleports or changes position quickly

### Visibility / atmosphere
- Confirm torch, checkpoint, and projectile lights render visibly
- Confirm the ambient lighting does not make the scene too dark or too washed out
- Check that light glows are readable without obscuring gameplay

### Weather / darkness effects
- Trigger night/darkness transitions or weather effects
- Confirm background light changes do not leave the screen black
- Confirm any flash or lightning state resolves cleanly

### Performance
- Run a busy scene with many lights
- Observe whether panning, combat, and movement remain smooth
- Watch for excessive frame drops caused by ray rendering or lighting culling
- Confirm reduced glare and better culling behaviour are noticeable

### Disposal safety
- Enter and exit multiple screens
- Confirm there are no crashes on shutdown
- Confirm no stale light handlers remain active
- Confirm no null service access occurs on disposal

## Test pass criteria

The lighting system should pass when:

- `LightingService` is always present when needed
- `LightingEngine` renders on each frame during lit pass
- all light-enabled entities stay synced to their parent transforms
- no black-screen or null-render issues occur
- disposing screens clears services and light resources cleanly
- performance remains acceptable in active scenes

## Known risks / what to watch for

- `RayHandler` creation without a valid world or camera
- disposing lights before the screen unloads
- incorrect contact filter values causing lights to pass through or block unexpectedly
- ambient light being too high or too low for readability
- blur settings causing visual shimmer or performance issues
- global light updates interacting poorly with weather or darkness transitions

## Recommended regression checks before a merge

Before a merge, run:
- all lighting-related unit tests
- render lifecycle tests
- sandbox/integration tests
- at least one manual gameplay session in a lit area
- one manual check for screen transitions and disposal
- one performance check in a scene with multiple active lights

## Final notes

The current implementation is a clean and lightweight Box2D Light wrapper, and the `sprint-4-ui-team-features` PR indicates the lighting system is being treated as a gameplay and visual feature rather than a debug-only component. The current test suite already covers the main service lifecycle and render integration points, but manual lighting checks remain important for visual quality and performance validation.