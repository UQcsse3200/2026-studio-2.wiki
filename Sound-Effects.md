Sound effects give feedback for player, enemy, weapon and environment actions. Sounds are played in response to events the game already fires (e.g. `jumpAccepted`, `hurt`, `chaseStart`), so other teams' logic didn't need to change, only small hooks were added. Each level also has its own looping ambience. All game audio goes through a master volume set in the Settings menu.

## Key Components
- `SoundEffects`: Shared list of every gameplay sound (`FILES`), with `load()` / `unload()` to load the whole list and `play(path, volume)` to play a sound safely (does nothing if it isn't loaded).
- `GameVolume`: Holds the master volume (0 to 1). Every sound is played at `GameVolume.scale(volume)` and every music track is set with `GameVolume.setMusicVolume(music, volume)`, so the slider affects all audio and playing music updates straight away.
- `ButtonSound`: Plays the UI click for buttons, waiting 0.35s before a screen change so the click isn't cut off.
- `PlayerSoundComponent`: Added to the player in `PlayerFactory`. Listens to player events and plays jump, hurt, pickup, potion, shop, grapple and item switch sounds.
- `ChaseSoundComponent`: Added to enemies in `EnemyFactory`. Plays a sound when the enemy starts chasing the player, at most once every 10 seconds. Takes the sound file and volume so each enemy can have its own sound.
- `EnemyDeathComponent`: Plays a death sound once when an enemy's health reaches 0. Each enemy type passes its own sound (skeleton, vulture, necromancer, Calypso); others use `enemy_Death.wav`.
- `SummonSoundComponent`: Added to the necromancer. Plays a sound when it summons an enemy (`spawnEntity`).
- `CalypsoSoundComponent`: Added to the Calypso boss. Plays wind-up, hit, teleport (at most once every 2s), hurt and phase-change sounds. Her death sound is handled by `EnemyDeathComponent`.
- `SeagullSoundComponent`: Level 1. Plays 2–3 random seagull calls per level, the first after 15–30s, then every 40–90s.
- `RainSoundComponent`: Level 3. Sets the storm loop's volume from the player's height (0.25 at the bottom, 0.7 at the top), using the same formula as the rain visuals.
- `ThunderSoundComponent`: Level 3. Plays close thunder at 5s and far thunder at 13s of a 20s cycle.
- `CheckpointComponent`: Plays the checkpoint sound once, the first time a checkpoint is activated.

## Where sounds are loaded
`SoundEffects.load()` is called by both `LevelsGameScreen` (Levels 1-3) and `SandboxGameArea`, so every sound works in the levels and the sandbox. They are unloaded with `SoundEffects.unload()` when the screen or area is disposed.

Level ambience is loaded by each level's game area (`Level1GameArea`, `Level2GameArea`, `Level3GameArea`) and stopped when the area is disposed. The seagull clips and thunder sounds are loaded with their level, not in `SoundEffects.FILES`.

## Player Jump Feedback

`PlayerSoundComponent` listens to `jumpAccepted` and plays the jump effect through the shared sound-effects path.

Both accepted ground jumps and grapple jumps produce this event. Rejected attempts do not play a jump sound.

`jumpStart` remains the ground-takeoff animation event. New feedback should use the event that represents the behaviour being presented rather than assuming every input request succeeds.

## Level Ambience
Instead of separate music for every level, each level has a looping ambience track so the world sounds alive without competing with the sound effects.

| Level | File | Volume | Notes |
|---|---|---|---|
| Level 1 | `level1_ambience.ogg` | 0.15 | Seamless wind loop, plus random seagull calls (`SeagullSoundComponent`) |
| Level 2 | `level2_ambience.ogg` | 0.15 | Jungle loop |
| Level 2 | `level2_waterfall.ogg` | 0.5 | Muffled, slowed waterfall in the distance |
| Level 3 | `rain_loop.ogg` | 0.25 – 0.7 | Ocean storm loop, louder the higher the player climbs (`RainSoundComponent`), plus thunder (`ThunderSoundComponent`) |

Opening the pause menu pauses all ambience and stops any seagull or thunder sound; closing it resumes the ambience.

## Sound List

| Sound | File | Plays when | Volume | Where |
|---|---|---|---|---|
| Jump | `jump.ogg` | `jumpAccepted` event | 0.75 | `PlayerSoundComponent` |
| Player hurt | `hurt_player_1-4.wav` | `hurt` event, one of 4 picked at random | 0.3 / 0.3 / 1.0 / 0.6 | `PlayerSoundComponent` |
| Item pickup | `itempickup02.wav` | `itemPickedUp` | 0.6 | `PlayerSoundComponent` |
| Coin pickup | `itempick.wav` | `goldPickedUp` | 1.0 | `PlayerSoundComponent` |
| Potion (health/speed) | `Drink_01.wav` then `Drink_02.wav` 0.45s later | `itemUsed` with a health or speed potion | 0.9 | `PlayerSoundComponent` |
| Item switch | `itemSwitch.wav` | `inventorySelectionChanged` | 0.15 | `PlayerSoundComponent` |
| Shop open | `shop_door_creak.ogg` then `shop_bell.ogg` 0.3s later | `openShop` | 0.4 / 0.25 | `PlayerSoundComponent` |
| Shop buy | `shop_kaching.ogg` | `itemPurchased` | 0.35 | `PlayerSoundComponent` |
| Grapple attach | `grapple_attach.ogg` | `grappleAttached` | 0.5 | `PlayerSoundComponent` |
| Grapple miss | `grapple_fail.ogg` | `grappleFailed` | 0.3 | `PlayerSoundComponent` |
| Rope creak | `grapple_creak_1/2.ogg` | `grappleSwing`, at most once every 1.5s | 0.15 | `PlayerSoundComponent` |
| Grapple fire | `Arrow_release.wav` | grapple arrow fired | 0.25 | `GrappleComponent` |
| Bow shot | `shoot.ogg` | an arrow is fired | 0.5 | `BowComponent` |
| Poison flask smash | `Bottle Break.wav` | thrown poison flask hits something | 0.45 | `ArrowProjectileComponent` |
| Skeleton chase | `skeleton_rattle.ogg` | skeleton warrior/archer starts chasing (10s cooldown) | 0.8 | `ChaseSoundComponent` |
| Vulture screech | `osprey.ogg` | vulture starts chasing (10s cooldown) | 0.25 | `ChaseSoundComponent` |
| Necromancer whisper | `necromancer_whisper.ogg` | necromancer starts chasing (10s cooldown) | 0.5 | `ChaseSoundComponent` |
| Necromancer summon | `necromancer_summon.ogg` | necromancer spawns an enemy | 0.5 | `SummonSoundComponent` |
| Enemy death | `enemy_Death.wav`, `skeleton_death.ogg`, `vulture_death.ogg`, `necromancer_death.ogg`, `calypso_death.ogg` | enemy health reaches 0 (plays once) | 0.6 | `EnemyDeathComponent` |
| Calypso wind-up / hit | `calypso_windup.ogg` / `calypso_hit.ogg` | `attackStart` / `sweepHit` | 0.5 / 0.6 | `CalypsoSoundComponent` |
| Calypso teleport | `calypso_teleport.ogg` | `hitPlayer` (2s cooldown) | 0.5 | `CalypsoSoundComponent` |
| Calypso hurt | `calypso_hurt.ogg` | `hurt` | 1.0 | `CalypsoSoundComponent` |
| Calypso phase change | `calypso_phase_start.ogg` / `calypso_phase2.ogg` | `beginBossPhaseChange` / `bossPhaseChanged` | 0.6 / 0.7 | `CalypsoSoundComponent` |
| Checkpoint | `checkpoint.ogg` | checkpoint first activated | 0.5 | `CheckpointComponent` |
| Seagulls | `seagull_1-4.ogg` | Level 1, 2–3 random calls | 0.35 | `SeagullSoundComponent` |
| Thunder | `thunder_close.ogg` / `thunder_far.ogg` | Level 3, 5s / 13s of a 20s cycle | 0.6 / 0.35 | `ThunderSoundComponent` |
| Crumbling platform | `rock_break.ogg` | repeats every 0.3s from when the player touches it, getting louder, then a final crack when it breaks | 0.08 -> 0.25 | `CrumblingPlatformComponent` |
| Level complete | `level_complete.wav` | `triggerNextLevel` | 1.0 | `LevelsGameScreen` |
| Button click | `Button_Sound_02.wav` | any button press | 0.7 | `ButtonSound` |

All sounds were levelled so they sit at a similar loudness in game. Music volumes (before the master volume is applied): main menu 0.1, gameplay 0.05, pause menu 0.1, win 0.13, lose 0.4, cutscene 0.1, emote instrument 0.3, minigames 0.25-0.4. Level ambience volumes are in the table above.

Removed in Sprint 4 (unused or replaced): `evil cyber laugh.wav` (replaced by `skeleton_rattle.ogg`), `rope_swing.wav` (replaced by `grapple_creak_1/2.ogg`), `Money_collected.wav`, `hit.ogg`, `mouse-click-press.wav`, `mouse-click-release.wav`.

## Volume Setting
The **Volume** slider is in both settings menus (from the main menu and from the pause menu), under UI Scale.
- Dragging the slider changes the volume straight away, including music that's already playing.
- Pressing **Apply** saves it to `settings.json` through `UserSettings` (`volume`, default 1.0).
- Leaving the menu without pressing Apply puts the volume back to the saved value.
- `UserSettings.applySettings()` calls `GameVolume.set()`, so the saved volume is used as soon as the game starts.

## Adding a New Sound
1. Put the file in `assets/sounds/`. Use `.ogg` or a plain 16-bit PCM `.wav`. WAVs exported with extra metadata (e.g. a `bext` chunk) or 32-bit float WAVs can fail to load in libGDX, which stops the rest of the batch loading.
2. Add the path to `SoundEffects.FILES`.
3. Play it with `SoundEffects.play("sounds/your_sound.wav", volume)`. If you play a `Sound` or `Music` directly, use `GameVolume.scale(volume)` for sounds and `GameVolume.setMusicVolume(music, volume)` for music, otherwise it will ignore the volume slider.
4. For a sound tied to an enemy starting a chase, add `new ChaseSoundComponent("sounds/your_sound.ogg", volume)` to the enemy in `EnemyFactory`. For a death sound, pass the file to `createEnemy(target, config, deathSound)`.
5. For a looping level sound, load it in the level's game area and play it with `playLoopingMusic(path, volume)`. If it should pause with the game, add it to the list in `PauseMenuDisplay` and `PauseMenuOverlay`.

## Class Diagram

```mermaid
classDiagram
  class Component
  class SoundEffects {
    +List~String~ FILES$
    +load(ResourceService)$
    +unload(ResourceService)$
    +play(String path, float volume)$
  }
  class GameVolume {
    -float volume$
    +get()$ float
    +set(float)$
    +scale(float)$ float
    +setMusicVolume(Music, float)$
  }
  class ButtonSound {
    +playClick()$
    +playClickThen(Runnable)$
    +load(ResourceService)$
    +unload(ResourceService)$
  }
  class PlayerSoundComponent {
    -String[] HURT_SOUNDS$
    -float[] HURT_VOLUMES$
    +create()
    -playHurt()
    -playPotion(Object)
    -playShopEnter()
    -playRopeSwing()
  }
  class ChaseSoundComponent {
    -String soundPath
    -float volume
    -long lastPlayTime
    +create()
    -playChaseSound()
  }
  class SummonSoundComponent {
    -String soundPath
    -float volume
    +create()
  }
  class CalypsoSoundComponent {
    -long lastTeleportSound
    +create()
    -playTeleport()
  }
  class EnemyDeathComponent {
    -String deathSound
    -boolean dead
  }
  class SeagullSoundComponent {
    -int maxCalls
    -float timeUntilNextCall
    +update()
    +stopAll()$
  }
  class RainSoundComponent {
    -Entity player
    +update()
    ~volumeForHeight(float)$ float
  }
  class ThunderSoundComponent {
    +update()
    +stopAll()$
  }
  class CheckpointComponent
  class CrumblingPlatformComponent
  class UserSettings
  class PlayerFactory
  class EnemyFactory
  class LevelsGameScreen
  class SandboxGameArea
  class Level1GameArea
  class Level3GameArea

  Component <|-- PlayerSoundComponent
  Component <|-- ChaseSoundComponent
  Component <|-- SummonSoundComponent
  Component <|-- CalypsoSoundComponent
  Component <|-- EnemyDeathComponent
  Component <|-- SeagullSoundComponent
  Component <|-- RainSoundComponent
  Component <|-- ThunderSoundComponent
  Component <|-- CheckpointComponent
  Component <|-- CrumblingPlatformComponent
  PlayerSoundComponent ..> SoundEffects : plays through
  SummonSoundComponent ..> SoundEffects : plays through
  CalypsoSoundComponent ..> SoundEffects : plays through
  EnemyDeathComponent ..> SoundEffects : plays through
  ThunderSoundComponent ..> SoundEffects : plays through
  CheckpointComponent ..> SoundEffects : plays through
  SoundEffects ..> GameVolume : scales volume
  ChaseSoundComponent ..> GameVolume : scales volume
  SeagullSoundComponent ..> GameVolume : scales volume
  RainSoundComponent ..> GameVolume : sets music volume
  CrumblingPlatformComponent ..> GameVolume : scales volume
  ButtonSound ..> GameVolume : scales volume
  UserSettings ..> GameVolume : sets saved volume
  PlayerFactory ..> PlayerSoundComponent : adds to player
  EnemyFactory ..> ChaseSoundComponent : adds to enemies
  EnemyFactory ..> EnemyDeathComponent : adds with death sound
  EnemyFactory ..> SummonSoundComponent : adds to necromancer
  EnemyFactory ..> CalypsoSoundComponent : adds to Calypso
  Level1GameArea ..> SeagullSoundComponent : spawns
  Level3GameArea ..> RainSoundComponent : spawns
  Level3GameArea ..> ThunderSoundComponent : spawns
  LevelsGameScreen ..> SoundEffects : loads
  SandboxGameArea ..> SoundEffects : loads
```

## Sequence Diagrams

### Player gets hurt
```mermaid
sequenceDiagram
  participant C as CombatStatsComponent
  participant P as PlayerSoundComponent
  participant S as SoundEffects
  participant V as GameVolume
  participant R as ResourceService
  C->>P: trigger "hurt"
  P->>P: pick random grunt (1-4)
  P->>S: play("hurt_player_n.wav", volume)
  S->>R: containsAsset / getAsset
  S->>V: scale(volume)
  V-->>S: volume x master volume
  S->>R: sound.play(scaled volume)
```

### Enemy starts chasing
```mermaid
sequenceDiagram
  participant T as ChaseTask
  participant E as ChaseSoundComponent
  participant G as GameTime
  participant V as GameVolume
  T->>E: trigger "chaseStart"
  E->>G: getTime()
  alt last sound was under 10s ago
    E-->>E: do nothing
  else cooldown finished
    E->>V: scale(volume)
    E->>E: play rattle / screech / whisper, save time
  end
```

### Calypso gets hit and changes phase
```mermaid
sequenceDiagram
  participant B as Calypso (events)
  participant C as CalypsoSoundComponent
  participant D as EnemyDeathComponent
  participant S as SoundEffects
  B->>C: trigger "hurt"
  C->>S: play("calypso_hurt.ogg", 1.0)
  B->>C: trigger "beginBossPhaseChange"
  C->>S: play("calypso_phase_start.ogg", 0.6)
  B->>C: trigger "bossPhaseChanged"
  C->>S: play("calypso_phase2.ogg", 0.7)
  B->>D: health reaches 0
  D->>S: play("calypso_death.ogg", 0.6)
```

### Level 3 rain and thunder
```mermaid
sequenceDiagram
  participant E as EntityService
  participant R as RainSoundComponent
  participant T as ThunderSoundComponent
  participant V as GameVolume
  participant S as SoundEffects
  loop every frame (not while paused)
    E->>R: update()
    R->>R: volumeForHeight(player y)
    R->>V: setMusicVolume(rain_loop, volume)
    E->>T: update()
    T->>T: advance 20s cycle
    alt crossed 5s
      T->>S: play("thunder_close.ogg", 0.6)
    else crossed 13s
      T->>S: play("thunder_far.ogg", 0.35)
    end
  end
```

### Changing the volume slider
```mermaid
sequenceDiagram
  participant U as Player
  participant M as SettingsMenuDisplay
  participant V as GameVolume
  participant S as UserSettings
  U->>M: drag Volume slider
  M->>V: set(value)
  V->>V: update all playing music
  U->>M: press Apply
  M->>S: settings.volume = value, save
  S->>V: set(saved volume)
```

## Testing
See [Sound Effects Test Plan](Sound-Effects-Test-Plan)

## Sound Credits
| File | Source | Author | Licence |
|---|---|---|---|
| `Bottle Break.wav` | [Breaking Bottle](https://opengameart.org/content/breaking-bottle) (OpenGameArt) | spookymodem | CC-BY 3.0 |
| `enemy_Death.wav` | [Goblin Death](https://opengameart.org/content/goblin-death) (OpenGameArt) | spookymodem | CC-BY 3.0 |
| `osprey.ogg` | [Osprey Sound](https://opengameart.org/node/132784) (OpenGameArt) | AntumDeluge | CC-BY-SA 4.0 |
| `rock_break.ogg` | [Breaking Rock](https://opengameart.org/content/breaking-rock) (OpenGameArt) | themightyglider | CC0 |
| `shoot.ogg` | [Bow & Arrow Shot](https://opengameart.org/content/bow-arrow-shot) (OpenGameArt) | dorkster | CC-BY-SA 3.0 |
| `level_complete.wav` | [Win Sound 2](https://opengameart.org/content/win-sound-2) (OpenGameArt), clip 2-3 converted to 16-bit | remaxim | CC-BY-SA 3.0 |
| `hurt_player_1-4.wav` | [Character damage and other physical exertion](https://freesound.org/people/randbsoundbites/sounds/797850/) (Freesound), cut into 4 clips | randbsoundbites | CC0 |
| `itemSwitch.wav` | [Switch Flip #1](https://freesound.org/people/IanStarGem/sounds/278205/) (Freesound), trimmed to 0.15s | IanStarGem | CC0 |

### Sprint 4 credits

| Game file(s) | Source | Author | Licence |
|---|---|---|---|
| `level1_ambience.ogg` | [Freesound 659004](https://freesound.org/people/Tom_Kaszuba/sounds/659004/) "Wind at ocean shore" | Tom_Kaszuba | CC0 |
| `seagull_1–4.ogg` | Pixabay 272695 "Seagull sound effect" | u_up4clmd95a | Pixabay Content License |
| `level2_ambience.ogg` | Pixabay 530682 "Forest sound" | dariocoiro | Pixabay Content License |
| `level2_waterfall.ogg` | Pixabay 149379 "Waterfall in the forest" | nickype | Pixabay Content License |
| `rain_loop.ogg` | Pixabay 562429 "Immersive ocean storm ambience" | chrysalyn | Pixabay Content License |
| `thunder_close.ogg` | Pixabay 521194 "Thunder clap" | u_q2hb2391vb | Pixabay Content License |
| `thunder_far.ogg` | Pixabay 191991 "Thunderstorm ambience" | Universfield | Pixabay Content License |
| `shop_door_creak.ogg` | Pixabay 515253 "Heavy wooden creaking" | Dragon Studio | Pixabay Content License |
| `shop_bell.ogg` | Pixabay 543932 "Shop door bell" | cartoon_music | Pixabay Content License |
| `shop_kaching.ogg` | Pixabay 376867 "Cash register kaching" | Dragon Studio | Pixabay Content License |
| `grapple_creak_1.ogg`, `grapple_creak_2.ogg` | Pixabay 449628, 449631 "Rope & leather tension" | oxidvideos | Pixabay Content License |
| `grapple_attach.ogg` | Pixabay 146419 "Arrow body impact" | dennish18 | Pixabay Content License |
| `grapple_fail.ogg` | Pixabay 234253 "Swing whoosh in room 2" | floraphonic | Pixabay Content License |
| `checkpoint.ogg` | Pixabay 317280 "Short fire whoosh" | djartmusic | Pixabay Content License |
| `skeleton_rattle.ogg` | Pixabay 595598 "Armored skeleton" | wowfoxz | Pixabay Content License |
| `skeleton_death.ogg` | Pixabay 121580 "Bone crack 3" | Universfield | Pixabay Content License |
| `vulture_death.ogg` | Pixabay 382721 "Macaw sound" | Dragon Studio | Pixabay Content License |
| `necromancer_death.ogg` | Pixabay 378650 "Dark magic 1" | yodguard | Pixabay Content License |
| `necromancer_summon.ogg` | Pixabay 378639 "Fire magic 5" | yodguard | Pixabay Content License |
| `necromancer_whisper.ogg` | Pixabay 100425 "Demonic whisper" | freesound_community | Pixabay Content License |
| `calypso_windup.ogg` | Pixabay 376889 "Whoosh cinematic" | Dragon Studio | Pixabay Content License |
| `calypso_hit.ogg` | Pixabay 478377 "Elemental spell impact water" | Dragon Studio | Pixabay Content License |
| `calypso_teleport.ogg` | Pixabay 244951 "Magic twinkle" | Universfield | Pixabay Content License |
| `calypso_phase_start.ogg` | Pixabay 112906 "Ocean waves" | solarmusic | Pixabay Content License |
| `calypso_phase2.ogg` | Pixabay 543523 "Cinematic intro whoosh with deep bass drop" | chrysalyn | Pixabay Content License |
| `calypso_hurt.ogg`, `calypso_death.ogg` | AI-generated with ElevenLabs Sound Effects (see AI declaration) | ElevenLabs | ElevenLabs free plan: attribution given, non-commercial |

All Sprint 4 clips were trimmed, loudness-levelled and converted to OGG for the game.
