## Introduction

**Spin the Wheel** is a minigame where the player spins a wheel and is awarded whatever
item the pointer lands on.

## Key Components
* **Wheel Item** - A single segment on the wheel, holding its label and value: `WheelItem`.
* **Wheel Logic** - Picks the winner and calculates the wheel's angles, with no rendering: `WheelLogic`.
* **Wheel Display** - Builds the wheel and animates the spin: `SpinTheWheelDisplay`, extends `UIComponent`.
* **Wheel Actions** - Returns the player to the minigame select menu: `SpinTheWheelActions`.
* **Wheel Screen** - Loads the wheel's textures and builds its UI entity: `SpinTheWheelScreen`, extends `MinigameScreen`.

# Implementation

## Wheel items

Each segment is a record holding the label drawn on it and the amount awarded when it wins:

``` Java
public record WheelItem(String name, int value) {}
```

## Wheel layout

The wheel is drawn inside two nested groups. The inner group holds the disc, spokes and labels and
is the thing that rotates. The pointer sits in the outer container so it stays fixed while the
wheel turns beneath it.

```text
container (fixed)
├── wheelGroup (rotates)
│   ├── disc
│   ├── spoke × n        at seg * i
│   └── label × n        at (seg * i) + seg / 2
└── pointer              at 90 degrees (top)
```

`seg = 360 / n` degrees

## Landing on the winner

`spin()` picks the winning index first, then the display asks `getTargetRotation()` where to
animate to. The wheel always rotates forwards through at least `FULL_TURNS` whole turns before
settling:

``` Java
float landing = pointerAngle - getWinningAngle();
float delta = wrap360(landing - currentRotation);
return currentRotation + delta + (fullTurns * 360f);
```

## UML Diagram

```mermaid
classDiagram
    class WheelLogic {
        -List~WheelItem~ items
        -Random random
        -int winningIndex
        +spin() WheelItem
        +getItems() List~WheelItem~
        +getWinningAngle() float
        +getTargetRotation(float, float, int) float
    }

    class WheelItem {
        +name() String
        +value() int
    }

    class SpinTheWheelDisplay {
        -WheelLogic wheel
        -Group wheelGroup
        -Label resultLabel
    }

    class SpinTheWheelActions {
        -GdxGame game
    }

    class SpinTheWheelScreen

    WheelLogic "1" *-- "*" WheelItem
    SpinTheWheelDisplay --> WheelLogic
    SpinTheWheelScreen --> SpinTheWheelDisplay
    SpinTheWheelScreen --> SpinTheWheelActions
```

# Usage

## Key Public Methods

| Method | Purpose |
| --- | --- |
| `WheelLogic(items)` | Create a wheel from a list of items |
| `spin()` | Randomly select and return a winning item |
| `getItems()` | Get a unmodifiable copy of the wheel's items |
| `getWinningAngle()` | Get the centre angle of the winning segment, in degrees |
| `getTargetRotation(currentRotation, pointerAngle, fullTurns)` | Get the rotation to animate to so the winner lands under the pointer |

## Example Usage

``` Java
List<WheelItem> items =
    List.of(new WheelItem("Wood", 10), new WheelItem("Stone", 20), new WheelItem("Gold", 50));

WheelLogic wheel = new WheelLogic(items);

WheelItem result = wheel.spin();
float target = wheel.getTargetRotation(wheelGroup.getRotation(), 90f, 4);
```

## Changing the items on the wheel

The wheel's contents are defined in `SpinTheWheelScreen.createItems()`, in the order they appear
around the wheel. Segment sizes, spokes and labels are all derived from the list size, so adding or
removing an item needs no other changes:

``` Java
private static List<WheelItem> createItems() {
  return List.of(
      new WheelItem("Wood", 10),
      new WheelItem("Stone", 20),
      new WheelItem("Iron", 30),
      new WheelItem("Gold", 50));
}
```

# Assets

| Asset | File | Sprite
| --- | --- | --- |
| Wheel disc | `images/minigames/spinthewheel/wheel-disc.png` | <img src="https://github.com/UQcsse3200/2026-studio-2/blob/main/source/core/assets/images/minigames/spinthewheel/wheel-disc.png" width="160"> |
| Segment divider | `images/minigames/spinthewheel/wheel-spoke.png` | <img src="https://github.com/UQcsse3200/2026-studio-2/blob/main/source/core/assets/images/minigames/spinthewheel/wheel-spoke.png" width="160"> |
| Pointer | `images/minigames/spinthewheel/wheel-pointer.png` | <img src="https://github.com/UQcsse3200/2026-studio-2/blob/main/source/core/assets/images/minigames/spinthewheel/wheel-pointer.png" width="32"> |

# Testing

`WheelLogicTest` covers the logic that can be tested without a rendering context:

* An empty wheel is rejected
* `spin()` returns the item at the index chosen by `Random` (injected as a mock)
* Requesting the winning angle before a spin throws
* Every item on the wheel is reachable over repeated spins
