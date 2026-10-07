<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Introduction</h1>
<p><strong>Cyclops Timing Minigame</strong> is a minigame where the player attempts to move between rock formations (safe locations) in the cyclops' cave to hide from a cyclops enemy. Before moving to the next rock, the player attempts a timing minigame: a marker sweeps across a bar, and the player needs to stop the marker in the target zone (gold area).</p>
<p>Missing the timing costs the player a heart. Losing all 5 hearts ends the minigame with a game-over menu. Reaching the end of the cave wins the minigame and moves the player on to the next cutscene and Level 2.</p>
<h2>Key Components</h2>
<p>These are the key components necessary for the cyclops timing minigame to run as a self sustaining minigame:</p>
<ul>
<li>
<p>TimingBarLogic: The logic that moves a marker back and forward along a bar</p>
</li>
<li>
<p>TimingBarDisplay: The display element that shows the timing bar</p>
</li>
<li>
<p>CyclopsMinigameLogic: Game logic for minigame. Handles showing and running timing bar minigame, moving the player to the next location, and the loss / retreat / death states</p>
</li>
<li>
<p>CyclopsMinigameArea: Game area to load the map components (cave floor, player, rock formations) and loads and starts the minigame.</p>
</li>
<li>
<p>BlankTransitionScreenCover: A transition screen element for hiding the current screen while transitioning actions take place.</p>
</li>
<li>
<p>CyclopsHurtSoundComponent: Plays a hurt voice each time the player loses a heart. The voice gets more intense as hearts run out, and a heavier version plays on death.</p>
</li>
<li>
<p>CyclopsFloorRenderComponent: Draws the cave floor strip repeated across the room, with a dark fill below it.</p>
</li>
<li>
<p>CyclopsCameraFollowComponent: Moves the camera to follow the player horizontally, keeping the view inside the room.</p>
</li>
<li>
<p>CyclopsIntro: Owns the intro text box and decides when the minigame should start. The intro is skipped when restarting from the game-over menu.</p>
</li>
</ul>
<h1>Gameplay Loop</h1>
<ol>
<li>The intro text box explains the minigame. Left-click (or TAB) advances it, and the minigame starts when it closes.</li>
<li>The timing bar appears. The player left-clicks to stop the marker.</li>
<li><strong>Hit:</strong> the player runs to the next rock formation.</li>
<li><strong>Miss:</strong> the player is caught in the gap, loses 1 heart (2 HP) and plays a hurt sound, then runs back to the last rock and retries.</li>
<li><strong>Death:</strong> at 0 hearts, a heavier death sound plays and the GAME OVER menu appears with <strong>Restart</strong>, <strong>Main Menu</strong> and <strong>Exit Game</strong>. Restart reloads the minigame and skips the intro.</li>
<li><strong>Win:</strong> after the last rock, the player reaches the end of the cave. The game plays the post-cyclops cutscene, then loads Level 2.</li>
</ol>
<h3>Difficulty</h3>
<p>The target zone shrinks as the player progresses, going linearly from 20% of the bar at the first rock to 10% at the last. With 6 rocks, that is 20% → 18% → 16% → 14% → 12% → 10%. The zone flashes white when it shrinks, so the player notices the change.</p>
<h3>Room Layout</h3>
<ul>
<li>6 rock formations, spaced evenly across an 80-tile-wide room. The 3 formation sprites cycle across the 6 positions, and each is scaled to be about 1.7x the player's height.</li>
<li>The player is 1.5x bigger in the minigame only (<code>PlayerFactory</code> is unchanged).</li>
<li>The cave floor sits 20% up the screen, and the camera follows the player along the room.</li>
</ul>
<h1>Usage</h1>
<h3>Loading the Cyclops Minigame</h3>
<p>Loading the cyclops minigame involves switching to the minigame screen.</p>
<pre><code class="language-Java">game.setScreen(GdxGame.ScreenType.CYCLOPS_MINIGAME);
/* Where game :  GdxGame */
</code></pre>
<p>Alternatively,</p>
<p>The cyclops minigame can be loaded and switched to by triggering the <code>load</code> command from the CyclopsMinigameEventHandler, which is retrieved via <code>ServiceLocator.getCyclopsMinigameEventHandler()</code>. Then <code>trigger("load")</code>.</p>
<p>From the debug terminal (F1), run <code>cyclopsMinigame load</code>.</p>
<h3>Loading Cyclops Minigame Area</h3>
<p>To create and load the Cyclops Minigame Area, call the following code from a screen.</p>
<pre><code class="language-Java">CameraComponent camera = renderer.getCamera();
TerrainFactory terrainFactory = new TerrainFactory(render.getCamera());

CyclopsMinigameArea minigame = new CyclopsMinigameArea(camera, terrainFactory);
minigame.create();
</code></pre>
<p>on create, the minigame handles loading assets, spawning terrain and obstacles, and immediately starts the minigame logic at the end of the create method.</p>
<h3>Creating the Minigame Logic</h3>
<pre><code class="language-Java">public CyclopsMinigame(
    TimingBarLogic logic,
    TimingBarDisplay display,
    TerrainComponent terrain,
    Entity player
)
</code></pre>
<p>The cyclops minigame logic relies on 4 classes:</p>
<ol>
<li>TimingBarLogic: The logic behind the sweeping marker</li>
<li>TimingBarDisplay: The display of the timing bar</li>
<li>TerrainComponent: The terrain that the cyclops minigame is being called in. (e.g <code>TerrainComponent terrain = terrainFactory.createTerrain(TerrainFactory.TerrainType.CYCLOPS_ROOM</code>)</li>
<li>Entity: The player entity</li>
</ol>
<p>The terrain component is necessary as the cyclops minigame logic handles moving the player between safe / loss locations. Both of which are given through calls to: <code>setWinLocation(Gridpoint2)</code>, <code>setLossLocations(List&lt;Gridpoint2&gt;)</code>, <code>setSafeLocations(List&lt;Gridpoint2&gt;)</code></p>
<h1>Implementation Specifics and UML Diagram</h1>
<h3>Minigame States</h3>
<p><code>CyclopsMinigameLogic</code> runs as a state machine:</p>

State | What happens
-- | --
STOP | Minigame is not running
SHOW_DELAY | Short pause before the timing bar appears
PLAY | Timing bar is active, waiting for the player to click
HIDE_DELAY | Short pause after the click, before the outcome
PRE_MOVE / MOVING | Player runs to the next rock
LOSS | Player is caught in the gap and takes damage
RETREAT | Player runs back to the last rock to retry
DEATH | Player has 0 hearts; the game-over menu is shown
WIN | Player reached the end of the cave


<p>Manual testing: run the game, open the terminal with F1 and run <code>cyclopsMinigame load</code>. Miss a few times to check the hurt sounds and run-back, lose all hearts to check the game-over menu and Restart, and win through all 6 rocks to check the cutscene and Level 2 transition.</p></body></html><!--EndFragment-->
</body>
</html>