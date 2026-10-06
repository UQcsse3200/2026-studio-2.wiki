Testing plan for the map design to ensure completion is necessary as JUnit and mockito are not appropriate to simulate the complete environment, and as such, this test plan pertains to physically playtesting the levels. 

**Setup:** run `./gradlew desktop:run` from `source/`

**Cheats:**
For longer tests, requiring more skill due to the difficulty, cheats can be toggled on in TutorialGameScreen.java (cheats boolean set to true)! 
*Note: cheats in the future will be expanded to grant infinite health to assist with this test plan*

**Intended Progression**: For info on how the levels are intended to be completed, please see the level design wiki page [here](https://github.com/UQcsse3200/2026-studio-2/wiki/Game-Levels)

## Level 1
| ID | Steps | Expected Result |
|----|-------|-----------------|
|L1-1| Load into level 1 (currently the tutorial level) | Should spawn in the bottom left of the map with no items and 5 hearts of health |
|L1-2| Jump off the map | After spawning, intentionally fail the first jump and ensure you respawn at the start of the level with -1 heart of health |
|L1-3| Complete first few jumps and then land on a spike | Ensure 1 heart of health is removed from the player |
|L1-4| Continue completing jumps, ensuring each one is possible | All jumps should be possible |
|L1-5| Grapple across a gap that is too big to jump across (ensure Grapple was picked up at start of level) | Grapple should attach and be able to swing and detach to safely get to the other side |
|L1-6| Continue moving through the level and stand on a moving platform | Player should move with the moving platform whilst standing on it|
|L1-7| Enter the second half of the level with enemies. Ensure they take damage and die appropriately (Best to ensure you picked up arrows) | Enemies should die after a few successful arrow hits |
|L1-8| At the top of the second half of the level, complete the section by chaining 3 grapples together | The player should be able to move through this section without falling onto spikes |
|L1-9| Proceed through the level as intended, until you reach the end of the level | Upon walking through the end of the level, the second level should load |

## Level 2
| ID | Steps | Expected Result |
|----|-------|-----------------|
|L2-1| After completing level 1, the player should be in level 2 now | Level 2 is loaded, with player appropriately at the start of the level, with the same inventory state and health |
|L2-2| Jump off the map | Ensure the player respawns at the start of the current level | 
|L2-3| Use the dash mechanic to ensure the first two platform jumps are doable | The third platform should be reachable with little to no effort |
|L2-4| Continue through the level until the first spiky balls are encountered. Intentionally get hit by one | Two hearts of health should be removed from the player |
|L2-5| After completing the spiky ball section, stand on the crumbling platform | Platform should crumble after a short time |
|L2-6| Jump up through the ledge at the entrance of the enemy arena | The collision should be disabled, allowing the player to pass through the ledge |
|L2-7| Press S whilst standing on the ledge | The player should be able to fall back through the ledge |
|L2-8| Upon entering the arena, after a delay, enemies should begin to spawn. After defeating a certain amount they should stop spawning | Once enemies stop spawning, two platforms should appear above the arena to facilitate exiting the arena
|L2-9| Shoot the hidden button on the left hand side of the exit of the enemy arena (see level design sketch for location if unsure) | Shooting this button should trigger two platforms above and the top moving platform on the right of the level should begin moving |
|L2-10| Ensure the secret reward at the top of the map can be reached | The platform next to the button should be reachable. If a future sprint, the appropriate reward will be placed up there and should trigger |
|L2-11| Ensure the puzzle at the end of the level is doable and the state machine of the buttons/traps functions as expected | The result of this depends on which button you shoot. Ensure it aligns with expected results seen [here](https://github.com/UQcsse3200/2026-studio-2/wiki/Game-Levels#puzzle-solution) |
|L2-12| The end of this level should trigger the win condition screen | The win screen displays once the final platform is reached |