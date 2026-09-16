Manual/visual test cases for UI work that JUnit can't meaningfully assert on
(layout, animation, colour, texture swap-in). Covers: Main Menu, Pause Menu,
HUD (health bar + hotbar), Backpack, and the Game End screen.

**Setup:** run `./gradlew desktop:run` from `source/`.

---

## 1. Main Menu

| ID | Steps | Expected Result |
|----|-------|------------------|
| MM-1 | Launch the game. | Main menu loads with the Odysseus logo, a background image, and 5 buttons: **Play** and **Continue** in a left column, **Minigames** and **Settings** in a right column, **Exit** centred at the bottom. |
| MM-2 | Watch the background for ~5 seconds without interacting. | The background image gently shakes/jitters continuously (small, smooth back-and-forth motion) — it should never reveal a gap or edge at the screen border while shaking. |
| MM-3 | Hover/click each button. | Every button visibly swaps to its "down" art while pressed and back to "up" on release. |
| MM-4 | Click **Play**. | First cutscene is shown, with a static image and text appearing one character at a time. |
| MM-5 | Click or use **Tab** to progress through cutscenes. | Cutscenes play, with text appearing one character at a time. Clicking or pressing tab early displays the full text immediately. After the final cutscene, the screen fades to black, then fades in to the tutorial/game screen — no instant hard-cut. |
| MM-6 | Click **Exit**. | Application closes. |
| MM-7 | Resize or test at a different resolution (if supported). | Logo and all 5 buttons stay proportionally positioned — logo above the buttons, columns evenly spaced, Exit still centred — nothing overlaps or runs off-screen. |

---

## 2. Pause Menu

| ID | Steps | Expected Result |
|----|-------|------------------|
| PM-1 | Start a game, press **Esc**. | Game pauses; a menu appears with **Resume**, **Settings**, **Controls**, **Exit** buttons. |
| PM-2 | While paused, look at the gameplay behind the menu. | The game world underneath is visibly **blurred**; the pause menu itself is sharp/unblurred. |
| PM-3 | Click **Resume**. | Menu closes, blur clears, gameplay resumes immediately (player isn't stuck ignoring input). |
| PM-4 | Re-open the pause menu, click **Controls**. | A graphic showing the control scheme appears, with a Back button. |
| PM-5 | Click **Back** on the controls graphic. | Returns to the normal pause menu (Resume/Settings/Controls/Exit), still paused/blurred. |
| PM-6 | Click **Settings** from pause. | Settings screen opens; exiting it returns to the game screen (not the main menu). |
| PM-7 | Click **Exit** from pause. | Returns to the main menu. |

---

## 3. HUD — Health Bar

| ID | Steps | Expected Result |
|----|-------|------------------|
| HB-1 | Start a game and observe the top-left HUD. | A row of hearts is shown over a health-bar background image, aligned with no gaps/overlaps between hearts. |
| HB-2 | Take damage (fight an enemy or use the debug terminal — see GE-1 below for how to force state changes). | Hearts update to reflect lost health (full → damaged → empty/last-health art) in real time. |
| HB-3 | Reduce health to exactly 1 heart remaining. | The "last health" heart art is shown distinctly (different from a normal full heart) as a low-health warning. |
| HB-4 | Heal back up (potion/full heal, if available). | Hearts refill correctly, no leftover damaged/empty heart art from before. |

---

## 4. HUD — Inventory Bar (Hotbar)

| ID | Steps | Expected Result |
|----|-------|------------------|
| IB-1 | Start a game and look at the bottom hotbar. | A row of slots is shown, each drawn as a rounded box (dark teal-green fill, dark border) — **not** an image-based slot. |
| IB-2 | Press number keys **1–9**. | The slot matching the pressed number gets a visibly different border colour (**brown**) while all other slots keep the normal dark border — only one slot selected at a time. |
| IB-3 | Pick up an item. | It appears in the next open hotbar slot with its icon and a quantity label if stackable. |
| IB-4 | Press `.` / `,`. | Selection moves to the next/previous slot (border highlight moves accordingly). |
| IB-5 | Select an empty slot. | Slot still renders the rounded-box style (no broken/missing texture) with the selected border colour, just no item icon inside. |

---

## 5. Backpack

| ID | Steps | Expected Result |
|----|-------|------------------|
| BP-1 | Press **B**. | Backpack panel opens, styled to match the hotbar's rounded-box slots. |
| BP-2 | Press **B** again. | Backpack closes. |
| BP-3 | Click-and-drag an item from the backpack onto a hotbar slot. | A drag icon follows the cursor during the drag; releasing over a hotbar slot moves the item there and it disappears from its old backpack slot. |
| BP-4 | Drag an item and release it somewhere invalid (outside any slot). | Item returns to its original slot — nothing is lost or duplicated. |

---

## 6. Game End Screen (Win / Lose)

**Shortcut for testing without a full playthrough:** press **F1** to open the debug terminal, type `win` or `lose`, press Enter — this fires the same event a real win/death would.

| ID | Steps | Expected Result |
|----|-------|------------------|
| GE-1 | Trigger `lose` via the terminal (or die in-game). | A panel appears over gameplay: title **"GAME OVER!"**, a message that types out letter-by-letter (typewriter effect), and 3 buttons: **Restart**, **Main Menu**, **Exit Game**. |
| GE-2 | Trigger `win` via the terminal (or complete the level). | Same panel, title **"YOU WIN!"**, victory message. |
| GE-3 | Look at the 3 buttons' size relative to the panel. | Each button is a reasonably sized rectangle (roughly 200×70px) — **not** stretched to fill/overflow the whole panel or screen. |
| GE-4 | Click each of the 3 buttons in turn (re-trigger `lose` between tests). | **Restart**: logged as requested (no crash — full reset isn't wired up yet). **Main Menu**: returns to the main menu. **Exit Game**: closes the application. |
| GE-5 | Let the typewriter finish, then check the message is fully readable and doesn't overflow/clip the panel. | Full result text visible, wrapped correctly, no cut-off text. |

---

## Notes for testers
- Recently fixed bugs worth double-checking regressions on: the game-over screen used to **crash on death** (missing texture load) and its buttons used to render **full-screen-sized** — both fixed; GE-1/GE-3 above specifically guard against these coming back.
- If any `getAsset(...)` call throws on screen load, check that the texture path was added to that screen's `createTextures()`/texture-loading array — this has been the root cause of two bugs already.