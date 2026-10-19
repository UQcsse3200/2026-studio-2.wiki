# Arrow Selection Wheel

## Introduction

The arrow selection wheel lets the player switch between arrow types without leaving combat. Holding `Tab` opens a radial menu, moving the mouse points at a wedge, and letting go of `Tab` picks it. The wheel then selects the inventory slot holding that arrow, so the bow fires it from then on.

This page documents selection state, input handling, validation and the current display integration. The wheel exposes a small API and a set of events for collaborating UI components.

## Controls

| Input | Action |
|---|---|
| Hold `Tab` (bow equipped) | Open the wheel |
| Move mouse | Highlight the arrow type under the cursor |
| Release `Tab` | Select the highlighted type and close the wheel |
| Release `Tab` over the centre | Cancel, keep the current type |

While the wheel is open, attack input is ignored so the player can't fire an arrow mid-selection.

## Architecture

`ArrowWheelComponent` coordinates with `ArrowType`, `KeyboardPlayerInputComponent` and `ArrowWheelDisplay`. The input component sends events to the wheel, the wheel works out what was picked and selects the matching inventory slot, and the existing item-use path fires it.

### `ArrowType`

The shared arrow enum in `components.projectile` is used by the bow, projectiles and the wheel. The wheel offers three combat-arrow types:

| Type | Position | Inventory item |
| --- | --- | --- |
| Standard | Top | `STANDARD_ARROW` |
| Fire | 120° clockwise | `FIRE_ARROW` |
| Ice | 240° clockwise | `ICE_ARROW` |

`GRAPPLE`, `POISON` and `POTION` remain enum values but are not selectable wheel entries. Rope selection remains available through the inventory/hotbar.

The enum also does the direction maths. `forDirection(Vector2 offsetFromCentre)` takes the mouse position relative to the wheel's centre and returns the type whose wedge it lands in:

```java
float wedgeDegrees = 360f / WHEEL_TYPES.length;
float clockwiseFromTop = (90f - offsetFromCentre.angleDeg() + 360f) % 360f;
return WHEEL_TYPES[Math.round(clockwiseFromTop / wedgeDegrees) % WHEEL_TYPES.length];
```

Wedges are shared evenly between the entries in `WHEEL_TYPES`, clockwise from the top. The display and direction mapping read the same type list. Additional types also require inventory/projectile support, display assets and availability tests.

If the mouse is within `DEADZONE_RADIUS` (40px) of the centre, `forDirection` returns `null`. This stops a tiny mouse twitch from picking a type the player didn't mean to, and gives a way to cancel without selecting.

### `ArrowWheelComponent`

Sits on the player entity and holds the wheel's state: whether it's open, which type is highlighted, which type is selected, and which types are unlocked.

Arrows are inventory items (`STANDARD_ARROW`, `FIRE_ARROW`, `ICE_ARROW`) with ammo counts, and `ItemUseComponent` already fires whatever is in the selected inventory slot and consumes one. So rather than telling the bow directly, the wheel selects the inventory slot holding the chosen arrow and lets the normal item path do the firing. This keeps one source of truth for which arrow is fired and means ammo is always consumed correctly.

Availability requires a supported wheel type as well as the applicable unlock and inventory conditions. `isAvailable()` rejects unsupported types even when no inventory component is present. With an inventory, the player must hold ammunition for the selected type.

It listens for the following events:

- `openArrowWheel` – opens the wheel if a bow is equipped and it isn't already open
- `closeArrowWheel` – closes the wheel and applies whatever is highlighted
- `arrowWheelPointerMoved` – updates the highlight from a `Vector2` offset
- `bowEquipped` – tracks whether the player still has a bow; losing it mid-selection cancels the wheel
- `inventorySelectionChanged` – synchronizes selection without recursively selecting another slot
- `inventoryChanged` – applies ammunition-depletion fallback when appropriate

And fires five for anything that wants to react:

- `arrowWheelOpened` / `arrowWheelClosed`
- `arrowHighlighted` with the `ArrowType` now under the cursor
- `arrowSelected` with the confirmed `ArrowType`
- `arrowSelectionRejected` with the `ArrowType` that was refused

The state can also be read directly with `isOpen()`, `getHighlighted()`, `getSelected()` and `isAvailable(type)`. `setAvailable(type, unlocked)` locks or unlocks a type on top of the inventory check, for things like progression gating; a locked type still shows on the wheel but can't be picked.

### `KeyboardPlayerInputComponent`

`Tab` down triggers `openArrowWheel` and `Tab` up triggers `closeArrowWheel`. While the wheel is open, mouse movement is converted to an offset from the display-supplied centre (with y flipped so up is positive) and sent as `arrowWheelPointerMoved`. The screen centre is used as fallback.

The input component checks `isOpen()` before handling attack input and skips it while the wheel is up.

## Inventory Synchronization

| Event | Responsibility |
| --- | --- |
| `inventorySelectionChanged` | Synchronize selection and identify depletion without recursively selecting another slot |
| `inventoryChanged` | Apply ammunition-depletion fallback when appropriate |

This preserves deliberate selections of potions and rope arrows while avoiding recursive inventory-selection events.

## Selection Lifecycle

1. Player presses `Tab`. If a bow is equipped the wheel opens and `arrowWheelOpened` fires. If not, nothing happens.
2. Player moves the mouse. Each time the cursor crosses into a different wedge, `arrowHighlighted` fires with the new type. Moving back into the deadzone clears the highlight silently.
3. Player releases `Tab`. `arrowWheelClosed` fires, then one of:
   - Nothing highlighted: the previous type stays selected, no further event.
   - Highlighted type is locked, the player has no arrows of that type, or the bow was lost: `arrowSelectionRejected` fires with that type. The previous type stays selected.
   - Highlighted type is available: the inventory slot holding that arrow is selected, then `arrowSelected` fires.

Losing the bow while the wheel is open closes it straight away without selecting anything.

`arrowWheelClosed` always fires before `arrowSelected` or `arrowSelectionRejected`, so the UI can hide the wheel first and then play feedback.

## Drawing the Wheel

`ArrowWheelDisplay` renders a centred radial menu using Scene2D actors and generated textures. It shows three arrow icons, selection highlighting, reduced opacity for unavailable entries, and the selected icon and label in the centre.

The current display does not show per-wedge ammunition counts. Pointer calculations use the display's supplied centre, falling back to the screen centre.

## Hooking up the UI

The UI needs to:

1. Listen for `arrowWheelOpened` and `arrowWheelClosed` to show and hide the wheel.
2. On each frame while open, read `getHighlighted()`, `getSelected()` and `isAvailable(type)` to draw each wedge. Or listen for `arrowHighlighted` and only redraw when it changes.
3. Listen for `arrowSelectionRejected` to play a "locked" or "no ammo" effect.
4. Draw the centre deadzone using `ArrowType.DEADZONE_RADIUS` so what the player sees matches what the code detects.
5. Supply the display centre through `setScreenCentre(x, yFromTop)` so pointer offsets match the drawn position.

For example:

```java
ArrowWheelComponent wheel = player.getComponent(ArrowWheelComponent.class);
player.getEvents().addListener("arrowWheelOpened", this::show);
player.getEvents().addListener("arrowWheelClosed", this::hide);
player.getEvents().addListener("arrowHighlighted", (ArrowType type) -> highlight(type));
player.getEvents().addListener("arrowSelectionRejected", (ArrowType type) -> shake(type));
```

## Testing

Automated tests cover:

- Direction mapping for all three wedges and directions between wedge centres
- The centre deadzone and a null direction
- The wheel only opening when a bow is equipped
- Opening twice being a no-op
- Highlighting as the pointer moves between wedges
- Selecting on release moves the inventory selection to that arrow's slot
- Types the player has no arrows for are unavailable and get rejected
- Rejecting a locked type and keeping the old one
- Each wheel type mapping to the right inventory item
- Cancelling from the deadzone
- Closing when the bow is lost
- `Tab` opening and closing through the input component
- Attack input being blocked while the wheel is open

Relevant test classes:

- `ArrowTypeTest`
- `ArrowWheelComponentTest`
- `KeyboardPlayerInputComponentTest`
- `ArrowWheelDisplayTest`

Manual checks should verify pointer alignment, availability styling and selection feedback in the current centred display.

## Known Limitations

`POISON` is not a selectable wheel entry. Adding a poison arrow requires an inventory item and updates to the shared wheel list, display and tests.

Nothing calls `setAvailable` yet, so the only gating is "do you have the arrows". Progression-based unlocks are future work.

If the same arrow type sits in more than one inventory slot, the wheel picks the first one.

The display and input must agree on the wheel centre; layouts should supply it through `setScreenCentre`.

## Extending the Wheel

To add another wheel type:

1. Add inventory and projectile support.
2. Update the shared wheel-type list.
3. Supply display assets and availability rules.
4. Test wedge geometry, selection, cancellation and depletion together.

## Sprint 3 History

The [Sprint 3 page](Arrow-Selection-Wheel--Sprint-3) records the earlier wheel implementation. PR #212 has merged, and its layout is historical. Current display and synchronization behaviour is documented here.

Earlier coverage figures remain historical measurements.

## Relevant Development Links

- [Advanced Inventory System #93](https://github.com/UQcsse3200/2026-studio-2/issues/93)
- [Arrow selection wheel PR #101](https://github.com/UQcsse3200/2026-studio-2/pull/101)
- [Wheel selects the inventory slot PR #158](https://github.com/UQcsse3200/2026-studio-2/pull/158)

## Contribution Attribution

The arrow selection wheel, direction mapping, input wiring, inventory linking and associated tests were implemented by Aayush Singh Parmar (AayushSinghParmar). The shared `ArrowType` enum and `BowComponent` refactor it sits on are from Darcy Franklin's weapon refactor, and the inventory and item-use path it selects into is from Riki's advanced items work.
