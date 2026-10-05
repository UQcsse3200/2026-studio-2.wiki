# UI Team Style guide
This style guide outlines the visual and audio standards for the game user interface. All UI assets adhere to a pixel art aesthetic based on a 64x64 grid unit to ensure visual consistency, proper scaling, and an immersive user experience across all game screens.

## 1. Colour Scheme & Palette for each level
The interface color palette is derived from the **Desert Shores** environment palette, designed in collaboration with the map team. This warm, natural palette balances readability with thematic consistency.
- **Sands & Stones (#F3E6C6 to #594733):** Used for primary panel backgrounds, terrain frames, and container fills.
- **Rocks & Earth (#8E6F54 to #404B34):** Applied to heavy borders, structural frames, and grounded UI elements.
- **Accents & Details (#D47A3A, #E9C46A, #A3C9C6, #9079AD):** Reserved for interactive elements, highlights, item badges, and call-to-action buttons.
- **Shadows & Depth (#2F241C to #0D0F12):** Utilized for outlines, drop shadows, and high-contrast text backing.
### Provided by design committee for tutorial level inspiration
<img width="1530" height="1020" alt="desert_color_scheme" src="https://github.com/user-attachments/assets/2d53791a-768c-4a92-8a71-e38259065d0e" />

### Beach Level Placeholder image
<img width="2730" height="910" alt="odyssey_beach" src="https://github.com/user-attachments/assets/0240a2c3-b3f5-42d8-aa3d-adabcb1ec18d" />

### Level 2 placeholder image
<img width="1670" height="940" alt="image" src="https://github.com/user-attachments/assets/422c1d9e-0a39-45e3-bfcf-84a26721fe56" />


## 2. UI Backgrounds & Containers
All background containers and text boxes should be constructed using the standardized UI text box classes. Refer to the project wiki for implementation details and code examples: [Text Boxes Documentation](https://github.com/UQcsse3200/2026-studio-2/wiki/Text-Boxes).
**Parchment & Scroll Framing:** For narrative dialog, main menus, and pop-up windows, use the scroll framing template 
(Not finalised)


## 3. Typography & Font Rules
To maintain crisp visual alignment in pixel art rendering, the UI uses **Pixeloid Sans**. Ensure text is rendered without anti-aliasing artifacts and scaled in integer multiples.
- **Primary Font:** [Pixeloid Sans (dafont.com)](https://www.dafont.com/pixeloid-sans.font)
- **Font Scaling & Usage:** Use uppercase pixel fonts for button labels and section titles; use regular pixel sans for descriptive text.
<img width="506" height="63" alt="PixeloidSans" src="https://github.com/user-attachments/assets/31f0a6b0-6f57-421a-99cb-ca4dcb068ec3" />
<img width="505" height="79" alt="PixeloidSans-Bold" src="https://github.com/user-attachments/assets/fedba8e7-5d30-4e52-ace8-4baa0273a18f" />

## 4. Buttons & Interactive Elements
Buttons follow a carved wooden plank design with light sand/stone top borders and dark grounding outlines. All interactive buttons should provide distinct visual feedback for hover and pressed states.
- **Primary Action Buttons:** Wide wooden signs for main navigation (Play, Settings, Exit, Continue, Minigames).
- **Icon & Utility Buttons:** Square buttons with standardized icons (Home, Audio, Settings, Help, Heart, Close).
- **State Variations:** Text highlights transition from warm gold to soft yellow/white upon hover/focus.
<img width="217" height="72" alt="back_down_btn" src="https://github.com/user-attachments/assets/c98d9680-389b-41b5-84e1-ad0fbbf27bae" />
<img width="217" height="72" alt="back_up_btn" src="https://github.com/user-attachments/assets/b4528e1d-3611-4f4c-8161-b0e9a85058a1" />
<img width="217" height="72" alt="blackJack_down_btn" src="https://github.com/user-attachments/assets/7e88bb83-bfea-4b4b-a553-9b94c89966f0" />
<img width="217" height="72" alt="blackJack_up_btn" src="https://github.com/user-attachments/assets/6b7eb48c-f993-4153-8709-af9005369318" />
<img width="217" height="72" alt="continue_down_btn" src="https://github.com/user-attachments/assets/a659b1e5-e631-4168-98d1-cfff3062a506" />
<img width="217" height="72" alt="continue_up_btn" src="https://github.com/user-attachments/assets/2ddeaa80-82fa-464a-97c0-d800969390d3" />
<img width="217" height="72" alt="control_down_btn" src="https://github.com/user-attachments/assets/f807a26e-0089-43bf-bd46-f69926bce1a8" />
<img width="217" height="72" alt="control_up_btn" src="https://github.com/user-attachments/assets/5aa0f27e-9013-4a76-83f8-55957495b329" />
<img width="217" height="72" alt="cyclops_down_btn" src="https://github.com/user-attachments/assets/40f8883a-0679-416c-87e2-836cb7a1bd1e" />
<img width="217" height="72" alt="cyclops_up_btn" src="https://github.com/user-attachments/assets/a0589ece-a461-4c0b-96a1-153b36323038" />
<img width="217" height="72" alt="exit_down_btn" src="https://github.com/user-attachments/assets/3aa002cd-0f6a-47c6-82ce-b2b6f43947a9" />
<img width="217" height="72" alt="exit_game_down_btn" src="https://github.com/user-attachments/assets/3749e7f7-eeba-4203-afa4-c6cf052b6594" />
<img width="217" height="72" alt="exit_game_up_btn" src="https://github.com/user-attachments/assets/032318a7-af13-4785-81e2-bb19edcbdb25" />
<img width="217" height="72" alt="exit_up_btn" src="https://github.com/user-attachments/assets/ffe296a4-bc68-402c-b204-e089631b18c4" />
<img width="217" height="72" alt="main_menu_down_btn" src="https://github.com/user-attachments/assets/b5351ef4-e17d-46bc-a0d8-6fa16ac64d16" />
<img width="217" height="72" alt="main_menu_up_btn" src="https://github.com/user-attachments/assets/ce5d97fd-1b2a-4801-8464-92aa2466f67f" />
<img width="217" height="72" alt="minigames_down_btn" src="https://github.com/user-attachments/assets/4ef973cd-3669-4538-8db3-feadd1bf0438" />
<img width="217" height="72" alt="minigames_up_btn" src="https://github.com/user-attachments/assets/7925f41e-72f0-423f-bced-2e4fd585a589" />
<img width="217" height="72" alt="play_down_button" src="https://github.com/user-attachments/assets/e8b4c0f0-1729-491c-902e-0d9bf0db7dad" />
<img width="217" height="72" alt="play_up_btn" src="https://github.com/user-attachments/assets/d14e7af8-87d9-4c4d-9ec4-f98f570f5788" />
<img width="217" height="72" alt="quit_down_btn" src="https://github.com/user-attachments/assets/c80e5f3a-830d-4573-ad1e-9291af9c45f5" />
<img width="217" height="72" alt="quit_up_btn" src="https://github.com/user-attachments/assets/4b736390-6098-4e7d-9d2d-16b2165f57b4" />
<img width="217" height="72" alt="restart_down_btn" src="https://github.com/user-attachments/assets/81a35f91-565a-488d-97ea-dab9276dff5c" />
<img width="217" height="72" alt="restart_up_btn" src="https://github.com/user-attachments/assets/80d2ed24-d9e0-4270-8792-75ed0e04c624" />
<img width="217" height="72" alt="settings_down_btn" src="https://github.com/user-attachments/assets/aa15f5ba-46ee-44bc-886f-0f1bf078153b" />
<img width="217" height="72" alt="settings_up_btn" src="https://github.com/user-attachments/assets/62479859-0b88-42e4-a992-fcce99f73e70" />
<img width="217" height="72" alt="spin_down_btn" src="https://github.com/user-attachments/assets/e3bb25a5-7a70-4095-a0ac-5d11855ad7e0" />
<img width="217" height="72" alt="spinTheWheel_down_btn" src="https://github.com/user-attachments/assets/136316ae-2f11-486d-9266-3be09c164e72" />
<img width="217" height="72" alt="spinTheWheel_up_btn" src="https://github.com/user-attachments/assets/d7b974c3-321d-41b3-8c52-79a8d3867478" />
<img width="217" height="72" alt="spin_up_btn" src="https://github.com/user-attachments/assets/3c431680-e68c-4935-b5de-076574bd0730" />
<img width="217" height="72" alt="apply_down_btn" src="https://github.com/user-attachments/assets/15718137-4a66-49d8-aa28-c308561c58fc" />
<img width="217" height="72" alt="apply_up_btn" src="https://github.com/user-attachments/assets/2e6215d9-d9f4-49c5-b1d6-57286b142c79" />

## 5. In-Game HUD & Menus
In-game panels share one look: dark teal rounded boxes with a darker outline, white pixel text, and a **brown** border to mark the selected or highlighted element. Hotbar slots, the backpack, the item dictionary, the shop and the arrow wheel all reuse this box style so they read as one system. See [Player HUD](Player-HUD) for how each is built.

### Health bar & gold counter
The health bar is a wooden plank with a laurel-wreath player portrait and a row of red hearts (a lost heart shows as an empty outline). The gold counter sits below it: pixel-font amount followed by the gold coin.

<img width="400" alt="Health bar" src="images/hud-health-bar.png">
<img width="400" alt="Health bar with gold counter" src="images/hud-gold-counter.png">

### Hotbar
Eight rounded slots along the bottom of the screen. The selected slot has a brown border; stackable items show a white `x<count>` label in the corner.

<img width="700" alt="Hotbar" src="images/hud-hotbar.png">

### Backpack
The full inventory grid, with an **Item Details** panel beside it for the selected item.

<img width="700" alt="Backpack with item details" src="images/backpack-item-details.png">

### Arrow wheel
Three arrow icons in rounded boxes (standard, ice, fire). The tile being pointed at has the brown highlight border.

<img width="300" alt="Arrow wheel" src="images/arrow-wheel.png">

### Item dictionary
A grid of item slots on a dark teal panel. Undiscovered items show a `?`; clicking a discovered item opens its details page.

<img width="700" alt="Item dictionary grid" src="images/item-dictionary-grid.png">
<img width="700" alt="Item dictionary details" src="images/item-dictionary-details.png">

### Shop
A centred dark panel with one row per item (icon, name, quantity, price, **Buy** button) and a **Close** button at the bottom.

<img width="700" alt="Shop" src="images/shop-overlay.png">

### Game icon
The Dock/taskbar icon: a pixel-art archer on a rounded-square background.

<img width="150" alt="Game icon" src="images/game-icon-dock.png">

## 6. Music & Sound Effects (Audio Lead: Soumya)
Audio elements enhance gameplay feedback and reinforce the desert atmosphere.
- **Background Music (BGM):** Ambient desert melodies featuring warm acoustics and light percussion. BGM loops seamlessly in the background without overwhelming UI interaction sounds.
- **UI Sound Effects (SFX):** Tactile wooden click sounds for button presses, subtle paper/scroll rustles when toggling panels, and distinct chime cues for successful actions.

### **Audio Mixing Guidelines:**
Ensure UI SFX sits cleanly in the mid-high frequency range above BGM levels to maintain clear player feedback.
