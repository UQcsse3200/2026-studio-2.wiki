Level 2 – Parallax Background System

1. Overview
The Level 2 Parallax Background System was developed to improve the visual depth and presentation of Level 2. Instead of relying on a completely static background, the environment is divided into multiple visual layers that move at different rates.
The final implementation consists of three main layers:
1. Main Level Background – the primary Level 2 environment that moves slightly in response to player movement.
2. Cloud Layer – contains the clouds positioned in the upper region of the level and provides continuous environmental movement.
3. Mountain Layer – represents distant scenery and moves more slowly in response to player movement to create a sense of depth.
The combination of these layers produces a parallax effect while keeping the background visually consistent with the Level 2 environment.

2. Objectives
The main objectives of the Level 2 parallax background implementation were:
- Improve the visual quality of Level 2.
- Create a greater sense of depth in the environment.
- Introduce movement into the previously static background.
- Allow different background elements to move at different rates.
- Provide continuous movement for clouds.
- Ensure the background remains aligned with the game world.
- Prevent unwanted background sliding or visible gaps.
- Integrate the system with the existing LibGDX rendering architecture.

3. Background Layer Structure
The Level 2 background is divided into three visual layers.
Layer 1 – Main Background
The main background represents the primary environment of Level 2.
It provides the base scenery behind the gameplay elements and moves slightly according to player/camera movement.
The movement is intentionally subtle so that the background does not appear to move at the same speed as the player.
Layer 2 – Clouds
The cloud layer is separated from the main background so that the clouds can move independently.
The clouds are positioned primarily in the upper section of the level and move continuously across the screen.
This adds environmental movement while maintaining a clear view of the gameplay area.
Layer 3 – Mountains
The mountain layer represents distant scenery.
The mountains move at a slower rate than the player's movement, creating the visual impression that they are further away from the player.

4. Parallax Concept
Parallax scrolling is a graphical technique where different background elements move at different speeds relative to the player's or camera's movement.
For level 2 , movement can be represented as:
                    Player Movement
                          │
                          ▼
                 Movement Calculation
                          │
              ┌───────────┼───────────┐
              │           │           │
              ▼           ▼           ▼
        Main Background Mountains    Clouds
          Slow          30%       Independent
        Movement      Movement      Movement
              │           │           │
              └───────────┼───────────┘
                          ▼
                    Final Rendering

5. Movement Behaviour
5.1 Main Background
The main Level 2 background uses a small movement factor.
When the player moves horizontally, the background position changes slightly rather than following the player at the same speed.
This creates a subtle parallax effect while maintaining the visual continuity of the environment.
5.2 Mountain Layer
The mountain layer uses a parallax factor of approximately 0.3, meaning that the mountains move at around 30% of the corresponding player/camera movement.
5.3 Cloud Layer
The cloud layer uses independent continuous movement.
Clouds move horizontally across the screen regardless of whether the player is moving.
This makes the environment feel more dynamic and prevents the sky from appearing completely static.

6. System Architecture
The parallax system is integrated into the existing Level 2 game architecture.
The main components involved are:
- Level2GameArea
- BackgroundRenderComponent
- Level 2 background texture
- Mountain assets
- Cloud assets
Level2GameArea
Level2GameArea is responsible for integrating the background system into Level 2.
It handles the creation and configuration of the background as part of the level setup.
BackgroundRenderComponent
BackgroundRenderComponent manages the background layers and their rendering behaviour.
Its responsibilities include:
- Loading/using background textures
- Managing layer positions
- Applying parallax movement
- Updating background offsets
- Rendering the different background layers

7. Rendering Structure
The background elements are rendered in an appropriate order so that distant scenery remains behind the gameplay environment.
The general structure is ,
Level 2
│
├── Main Background
│
├── Mountain Layer
│
├── Cloud Layer
│
└── Game World
    ├── Platforms
    ├── Hazards
    ├── Collectibles
    └── Player
The exact rendering order should match the implementation in BackgroundRenderComponent and Level2GameArea.

8. Asset Management
The parallax background uses separate assets for the different visual elements.
These include:
- Level 2 background
- Mountain scenery
- Cloud images
Transparent PNG assets are used for the clouds so that their rectangular image backgrounds do not appear when rendered.
The assets are loaded through the existing LibGDX texture management system and reused during rendering.

9. Cloud Movement
The cloud layer provides continuous environmental movement.
The clouds:
- Are positioned in the upper region of the level.
- Move horizontally across the screen.
- Move independently of player movement.
- Use transparent image assets.
- Are positioned to avoid obstructing the gameplay area.
- Add visual activity to the otherwise static sky.
The cloud movement is intentionally subtle so that it complements rather than distracts from the gameplay.

10. Problems Encountered and Solutions
10.1 Background Sliding
During development, the background was observed to slide incorrectly across the screen while the player moved through the level.
This resulted in the background becoming visually disconnected from the level.
Solution:
The background positioning and movement calculations were adjusted so that the background movement is controlled relative to player/camera movement.
10.2 Incorrect Image Scaling
Some background images initially appeared cropped, enlarged, or incorrectly positioned.
Solution:
The texture scaling, dimensions, and positioning were adjusted to ensure that the background assets fit the Level 2 environment correctly.
10.3 Cloud Positioning
The clouds initially occupied too much of the screen and extended into areas where they were not intended to appear.
Solution:
The cloud layer was repositioned so that clouds remain primarily in the upper region of the level.
10.4 Layer Alignment
The different layers needed to remain visually consistent while moving at different speeds.
Solution:
The movement factors and offsets were adjusted to maintain the correct visual relationship between the main background, mountains, and clouds.

11. Performance Considerations
The parallax system performs lightweight positional updates and texture rendering during gameplay.
The background assets are loaded and reused rather than being recreated every frame. The movement calculations are also lightweight, allowing the system to operate alongside the existing game components without introducing significant computational overhead.

12. Known Limitations
The current implementation has the following limitations:
- Parallax movement factors are manually configured.
- Cloud movement uses simple continuous movement.
- Background assets require appropriate dimensions and positioning to avoid visible gaps.
- The implementation is currently configured specifically for Level 2.
- Additional levels would require their own background assets and configuration.

13. Future Improvements
Potential future improvements include:
- Making parallax factors configurable.
- Creating a reusable parallax system for other levels.
- Adding additional environmental layers.
- Improving seamless cloud looping.
- Adding more sophisticated cloud animations.
- Adding environmental effects such as weather or lighting changes.
- Improving background behaviour at level boundaries.

14. Conclusion
The Level 2 Parallax Background System improves the visual presentation of the level by introducing multiple independently controlled background layers.
The final implementation consists of a main background, mountain layer, and cloud layer. The main background and mountains respond to player/camera movement at different rates, while the clouds move continuously and independently.
This creates a stronger sense of depth and makes the Level 2 environment more dynamic while remaining integrated with the existing LibGDX game architecture.