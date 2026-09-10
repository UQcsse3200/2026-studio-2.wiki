# Text Box System — Test Plan

## Scope
Covers `TextConfig`, `TextBoxFactory`, and `TextBoxComponent`
(`com.csse3200.game.entities.configs` / `.entities.factories` / `.components`).

Out of scope: pixel-perfect visual regression testing, frame-rate/performance testing,
localisation/font-rendering correctness for non-Latin scripts.

## Test levels

| Level | What it covers | Tooling |
|---|---|---|
| Unit | Pure logic: colour/alignment parsing, config defaults, factory error handling, component constructor defensiveness | JUnit 5 + Mockito (`mockStatic`, `mockConstruction` — needs the inline mock maker) |
| Integration/manual | Anything needing a Gdx render loop: typewriter reveal timing, TAB input handling, page advancement, dismissal, on-screen scroll appearance, font rendering | Running the game + terminal `textbox` command, or your project's Gdx test harness (e.g. `GameExtension`) if one exists |

## Automated test cases

### TextConfigTest
| ID | Case | Expected result |
|---|---|---|
| TC-1 | Construct with no overrides | All fields match documented defaults (scroll palette, `fonts/scroll.fnt`, `"center"`, `["Test text"]`) |
| TC-2 | `pages` list | Is mutable (`ArrayList`), can append |
| TC-3 | `getTextColour()` with `"Color.WHITE"` | Resolves to `Color.WHITE` |
| TC-4 | `getTextColour()` with bare, lowercase name (`"white"`) | Resolves to `Color.WHITE` (case-insensitive) |
| TC-5 | `getBackgroundColour()` with unknown name | Falls back to `Color.TAN` |
| TC-6 | `getBorderColour()` with `null` / blank string | Falls back to `Color.BROWN` |
| TC-7 | `getTextAlignment()` with `"left"` / `"right"` / `"center"` / `"CENTRE"` | Resolves to `Align.left` / `Align.right` / `Align.center` / `Align.center` |
| TC-8 | `getTextAlignment()` with unknown / `null` / empty | Falls back to `Align.center` |

### TextBoxFactoryTest
| ID | Case | Expected result |
|---|---|---|
| TF-1 | `FileLoader.readClass` returns `null` | `createTextBox` logs and returns; does not throw |
| TF-2 | `FileLoader.readClass` returns a valid config | A `TextBoxComponent` is constructed and `.create()` is called on it exactly once |
| TF-3 | `TextBoxComponent` construction/`.create()` throws (simulated by running with no Gdx context) | Exception is caught inside `createTextBox`; does not propagate |

### TextBoxComponentTest
| ID | Case | Expected result |
|---|---|---|
| TB-1 | Construct with `pages = null` | Falls back to a single page: `[""]` |
| TB-2 | Construct with `pages = []` | Falls back to a single page: `[""]` |
| TB-3 | Construct with `fontPath = null` | `customFont` stays `null`; `Gdx.files` is never touched |
| TB-4 | Construct with `fontPath = "   "` (blank) | `customFont` stays `null` |
| TB-5 | Construct with a `fontPath` that fails to load (`Gdx.files.internal` throws) | Exception is caught internally; `customFont` stays `null`; construction does not throw |

## Manual / integration test cases
These need the game actually running (terminal `textbox` command against
`configs/textBoxes.json`), or your project's Gdx test harness if it can drive `create()`/`draw()`
directly.

| ID | Case | Steps | Expected result |
|---|---|---|---|
| MT-1 | Typewriter reveal | Open a text box with a long page | Characters appear progressively at `charsPerSecond` |
| MT-2 | Skip-ahead | Press **TAB** while a page is mid-reveal | Remaining characters of that page appear instantly |
| MT-3 | Page advance | Press **TAB** once a page is fully revealed, with more pages remaining | Box clears and starts retyping the next page from the start |
| MT-4 | Final dismiss | Press **TAB** once the *last* page is fully revealed | Box disappears and is disposed (no longer visible or interactable) |
| MT-5 | Single-page box | Configure `pages` with one entry | Behaves like MT-1–MT-2, and TAB after full reveal dismisses immediately (no page-advance step) |
| MT-6 | Colour overrides | Set custom `textColour`/`backgroundColour`/`borderColour` in JSON | Box renders with those colours instead of the scroll defaults |
| MT-7 | Alignment | Set `textAlignment` to `"left"`, `"center"`, `"right"` in turn | Text visibly aligns accordingly within the box |
| MT-8 | Custom font | Set `fontPath` to a real, valid `.fnt` asset | Text renders in that font instead of the skin default |
| MT-9 | Missing font | Set `fontPath` to a non-existent file | An error is logged; text still renders using the skin's default font (no crash) |
| MT-10 | Position anchoring | Compare box position on screen against configured `xPos`/`yPos` | Box position matches expectations under the current `table.setPosition(x, y, Align.top)` anchoring (changed from the previous bottom-left anchor — verify this is the intended anchor point) |


## Environment / tooling requirements
- JUnit 5 (Jupiter)
- Mockito with the inline mock maker (`mockStatic`/`mockConstruction` support) — either
  `mockito-inline` as a test dependency, or Mockito 5+, which defaults to it
- For manual/integration cases: a running instance of the game, with `configs/textBoxes.json`
  reachable from assets, and (for MT-8/MT-9) a real bitmap font asset to point `fontPath` at
