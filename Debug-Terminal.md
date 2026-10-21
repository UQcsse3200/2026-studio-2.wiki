# Introduction

The debug terminal is for developers to run commands while the game is running. When visible, the terminal is displayed in the bottom-left of the screen and commands can be typed into the terminal using the keyboard.

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/68d5ac7b1224717259ad97152c951fe4121c3626/assets/wiki/terminal.PNG" width="500">
</p>

The terminal uses the Command Pattern to action entered commands.

## Key Components
1. **Terminal** - Maintains the state of the terminal and actions commands: `Terminal`.
2. **Terminal Input Component** - Processes input and triggers state changes in the terminal:`KeyboardTerminalInputComponent`.
3. **Terminal Display** - Displays the terminal's UI: `TerminalDisplay`.
4. **Command** - Defines actions to be taken when the command is triggered: e.g. `DebugCommand`.

# Usage

The terminal can be toggled in and out of view using the `F1` key.

Commands can be triggered by typing into the terminal and pressing `enter`. When the name of the command followed by valid arguments is entered, the command is actioned. As an example, the "debug" command accepts the arguments "on" and "off". So `debug on` or `debug off` would be valid commands.

Commands must be added to the commands map in `Terminal.java` using `addCommand()`. They are composed of a name and an instance of the `Command` interface.  The following is an example for adding the debug command: 
``` Java
addCommand("debug", new DebugCommand());
```

# Commands

### killAllEnemies

Sets the health of each currently registered enemy to 0.

### spinTheWheel
Opens Spin the Wheel by triggering `"spinTheWheel"`.

### cyclopsMinigame
Controls the cyclops minigame. Usage: `cyclopsMinigame <command>`
- `load` - saves the player, plays the pre-cyclops cutscene and loads the minigame
- `start` / `stop` / `restart` - starts, stops or restarts the minigame
- `success` / `failure` - forces a timing hit or miss
- `show` / `hide` - shows or hides the timing bar


### blackjackMinigame
Opens the Blackjack minigame. Usage: `blackjackMinigame load`
- `load` - switches to the standalone [Blackjack](https://claude.ai/chat/Blackjack) screen (`MINIGAME_BLACKJACK`), starting a fresh best-of-five match with 100 stand-in gold

Any other argument, or none, is rejected and nothing happens. Available in the levels, the main game and the Cyclops room. See the [Blackjack](Blackjack) page for the match rules.

### skipLevel
Moves on to the next level (Level 1 to 2 to 3). Does nothing on the last level or while a minigame is open.

### cheats
Toggles cheat mode: zero gravity, free vertical movement and god mode.