# UI Team Style guide
This style guide outlines the visual and audio standards for the game user interface. All UI assets adhere to a pixel art aesthetic based on a 64x64 grid unit to ensure visual consistency, proper scaling, and an immersive user experience across all game screens.

## 1. Colour Scheme & Palette Level 1
The interface color palette is derived from the **Desert Shores** environment palette, designed in collaboration with the map team. This warm, natural palette balances readability with thematic consistency.
- **Sands & Stones (#F3E6C6 to #594733):** Used for primary panel backgrounds, terrain frames, and container fills.
- **Rocks & Earth (#8E6F54 to #404B34):** Applied to heavy borders, structural frames, and grounded UI elements.
- **Accents & Details (#D47A3A, #E9C46A, #A3C9C6, #9079AD):** Reserved for interactive elements, highlights, item badges, and call-to-action buttons.
- **Shadows & Depth (#2F241C to #0D0F12):** Utilized for outlines, drop shadows, and high-contrast text backing.
![Desert Shores](https://kommodo.ai/i/0sMpNnwrSxZcNuAL4hWK)
## 2. UI Backgrounds & Containers
All background containers and text boxes should be constructed using the standardized UI text box classes. Refer to the project wiki for implementation details and code examples: [Text Boxes Documentation](https://github.com/UQcsse3200/2026-studio-2/wiki/Text-Boxes).
**Parchment & Scroll Framing:** For narrative dialog, main menus, and pop-up windows, use the scroll framing template (`scroll_art.png`).
![scroll](https://kommodo.ai/i/TguU5aYisfqsJe58vQBX)
## 3. Typography & Font Rules
To maintain crisp visual alignment in pixel art rendering, the UI uses **Pixeloid Sans**. Ensure text is rendered without anti-aliasing artifacts and scaled in integer multiples.
- **Primary Font:** [Pixeloid Sans (dafont.com)](https://www.dafont.com/pixeloid-sans.font)
- **Font Scaling & Usage:** Use uppercase pixel fonts for button labels and section titles; use regular pixel sans for descriptive text.
![font 1](https://kommodo.ai/i/v6AYnagJ3ONOWjiYpESD)
![font 2](https://kommodo.ai/i/gcVf3GfVG0G5m732mhWp)
## 4. Buttons & Interactive Elements
Buttons follow a carved wooden plank design with light sand/stone top borders and dark grounding outlines. All interactive buttons should provide distinct visual feedback for hover and pressed states.
- **Primary Action Buttons:** Wide wooden signs for main navigation (Play, Settings, Exit, Continue, Minigames).
- **Icon & Utility Buttons:** Square buttons with standardized icons (Home, Audio, Settings, Help, Heart, Close).
- **State Variations:** Text highlights transition from warm gold to soft yellow/white upon hover/focus.
![buttons](https://kommodo.ai/i/RHNpBMEdUTMFW6vTXljj)
![apply 1](https://kommodo.ai/i/ypv7E8wyWyaUfrFPdHuv)
![apply 2](https://kommodo.ai/i/LBP6ku1NXXIqCY7kXoXY)
![back 1](https://kommodo.ai/i/OaZ4CeyLs7rqENxStMUz)
![back 2](https://kommodo.ai/i/npC3j0gxyEEcFUUXf4EM)
![blackjack 1](https://kommodo.ai/i/r8YZF76seKky8IWlrhbD)
![blackjack 2](https://kommodo.ai/i/cCDnA8etjl9Zr3vq49ic)
![continue 1](https://kommodo.ai/i/trwNQTE0bmY8Y2Ng4Cpt)
![continue 2](https://kommodo.ai/i/R2PxISMjAzkosDWAII0T)
![cyclops 1](https://kommodo.ai/i/WLVdru74D60yGJMh3DAo)
![cyclops 2](https://kommodo.ai/i/z0kNhPhTP10xifonTxs7)
![exit 1](https://kommodo.ai/i/AuDIxaREFHV9AI5GVitE)
![exit 2](https://kommodo.ai/i/8pqWetIp8mA4KJNiZMY4)
![minigames 1](https://kommodo.ai/i/Hd5rhzXHCvnv9kZAYHTG)
![minigames 2](https://kommodo.ai/i/oyjgbV1ElfQ7FagHmiSa)
![play 1](https://kommodo.ai/i/rCXSprVpNqqFrEF2Nf6C)
![play 2](https://kommodo.ai/i/zppdsADW9mVWN296r16Z)
![quit 1](https://kommodo.ai/i/T8hbr5FkpNE2wGhBqcIf)
![quit 2](https://kommodo.ai/i/ZcoGodnx9Fh13tGPFltG)
![settings 1](https://kommodo.ai/i/FzT50YYeVoIaDrKM1LeN)
![settings 2](https://kommodo.ai/i/pEa7EeqhkZdNffan2LrI)
![spin 1](https://kommodo.ai/i/Fi85wDoDDSJH9hzBV8gu)
![spin 2](https://kommodo.ai/i/DpW7701FpADi1dUF1bOd)]
![spin the wheel 1](https://kommodo.ai/i/LafuLh72IOmQ9qepeIW6)
![spin the wheel 2](https://kommodo.ai/i/BD2HcZrIr7HHcjQEJPCN)
## 5. Music & Sound Effects (Audio Lead: Soumya)
Audio elements enhance gameplay feedback and reinforce the desert atmosphere.
- **Background Music (BGM):** Ambient desert melodies featuring warm acoustics and light percussion. BGM loops seamlessly in the background without overwhelming UI interaction sounds.
- **UI Sound Effects (SFX):** Tactile wooden click sounds for button presses, subtle paper/scroll rustles when toggling panels, and distinct chime cues for successful actions.

### **Audio Mixing Guidelines:**
Ensure UI SFX sits cleanly in the mid-high frequency range above BGM levels to maintain clear player feedback.
