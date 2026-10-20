## Introduction

**Blackjack** is the minigame where Odysseus plays against the enchantress Circe. It is a **best-of-five match**: each round costs a fixed **1 gold**, and the first side to win **3 rounds** wins the match. Draws don't count towards the score. If the player can no longer afford the next round, they lose the match. After a loss, the match can be restarted with the player's gold refilled to **10**.

In the story, Blackjack takes place after Cutscene 4, and winning leads to Cutscene 5 and then Level 3 (see [#305](https://github.com/UQcsse3200/2026-studio-2/issues/305)). Until that hand-off is wired up, Blackjack opens as a standalone screen from the debug terminal.

## Key Components

* **Blackjack Logic** — Owns the deck, both hands, the gold balance, round resolution and the best-of-five match score: `Blackjack`.
* **Card** — A card made from a suit and a rank: `Blackjack.Card`.
* **Round Outcome** — Result of one round: `PLAYER_WIN`, `DEALER_WIN` or `PUSH`: `Blackjack.RoundOutcome`.
* **Match Result** — State of the match: `IN_PROGRESS`, `PLAYER_WON` or `DEALER_WON`: `Blackjack.MatchResult`.
* **Blackjack Config** — Lists the card, button, background and sound assets: `BlackjackConfig`.
* **Blackjack Display** — Builds the card table, deal animations, result pop-up, sounds, gold settlement and the match score: `BlackjackDisplay`, extends `UIComponent`.
* **Rules Display** — Shows the "i" button and the How to Play panel: `BlackjackRulesDisplay`, extends `UIComponent`.
* **UI Styles** — Shared wooden image buttons and the parchment pop-up background: `BlackjackUiStyles`.
* **Blackjack Actions** — Handles Back by switching to `MINIGAME_SELECT` (see the known issue under *Opening Blackjack*): `BlackjackActions`, extends `Component`.
* **Blackjack Screen** — Loads the assets, plays the music and builds the UI entity: `BlackjackScreen`, extends `MinigameScreen`.
* **Terminal Command** — Opens the Blackjack screen from the debug terminal: `BlackjackMinigameCommand`.

## Match flow

```text
          start of match (score 0 - 0)
                     |
     New Round: stake 1 gold, deal 2 cards each
                     |
            +--------+--------+
            |                 |
           hit              stand
            |                 |
       draw a card     Circe draws until 17
            |                 |
          bust? -------> resolve round (win / loss / push)
                              |
               settle gold, update score, play sound
                              |
             +----------------+-----------------+
             |                |                 |
      player has 3 wins  Circe has 3 wins,   neither
             |           or player can't        |
             |           afford 1 gold          |
             v                v                 v
        MATCH WON        MATCH LOST        next round
                              |
                 Restart: score 0 - 0, gold = 10
```

* **Natural blackjack:** if either hand is 21 straight after the deal, the round ends immediately.
* **Aces** count as 11, or as 1 when 11 would take the hand over 21.
* **The gold check** runs only once a round has ended, so a match never starts lost.
* **A win takes priority:** if the player reaches 3 wins, the match is won even if they can no longer afford another round.

## Rules and payouts

| Situation | Gold | Score |
| --- | --- | --- |
| Round starts | −1 (stake taken immediately) | — |
| Player wins the round | +2 (stake back plus 1) | Player +1 |
| Circe wins the round, or the player busts | 0 (stake lost) | Circe +1 |
| Push (equal totals, or both have blackjack) | +1 (stake refunded) | No change |
| Match lost, then restarted | Set to exactly 10 | Reset to 0 – 0 |

The player can read these rules in game: the **"i" button** in the top-left corner opens a How to Play panel.

## UML Diagram

```mermaid
classDiagram
    class Blackjack {
        +WINS_NEEDED$ int = 3
        +BET$ int = 1
        +REFILL_GOLD$ int = 10
        -List~Card~ deck
        -List~Card~ playerHand
        -List~Card~ dealerHand
        -int balance
        -int bet
        -RoundOutcome lastOutcome
        -int playerWins
        -int dealerWins
        +Blackjack(int startingBalance)
        +Blackjack(int startingBalance, Random random)
        +startNewRound()
        +hit()
        +stand()
        +getLastOutcome() RoundOutcome
        +getPlayerWins() int
        +getDealerWins() int
        +getMatchResult() MatchResult
        +isMatchOver() boolean
        +resetMatch()
        +getBalance() int
        +setBalance(int)
        +calculateHandValue(List~Card~) int
        -finishRound(RoundOutcome, String)
    }

    class RoundOutcome {
        <<enumeration>>
        PLAYER_WIN
        DEALER_WIN
        PUSH
    }

    class MatchResult {
        <<enumeration>>
        IN_PROGRESS
        PLAYER_WON
        DEALER_WON
    }

    class BlackjackDisplay {
        -Blackjack blackjack
        -InventoryComponent inventory
        -boolean rulesOpen
        +create()
        +toFront()
        +dispose()
        -tryStartRound()
        -settleGoldIfRoundOver()
        -restartMatch()
    }

    class BlackjackRulesDisplay {
        +RULES_OPENED$ String
        +RULES_CLOSED$ String
        +TABLE_RAISED$ String
        +MATCH_RULES$ List~String~
        +CARD_RULES$ List~String~
        +create()
        +isOpen() boolean
        +dispose()
    }

    class BlackjackUiStyles {
        <<utility>>
        +imageButton(String, String)$ ImageButton
        +parchment(List~Texture~)$ NinePatchDrawable
    }

    class BlackjackScreen {
        #getTextures() String[]
        #getSounds() String[]
        #createUI() Entity
    }

    Blackjack --> RoundOutcome
    Blackjack --> MatchResult
    Blackjack "1" *-- "*" Card
    BlackjackDisplay --> Blackjack
    BlackjackDisplay --> InventoryComponent
    BlackjackDisplay ..> BlackjackUiStyles
    BlackjackRulesDisplay ..> BlackjackUiStyles
    BlackjackDisplay ..> BlackjackRulesDisplay : listens for rules events
    BlackjackScreen --|> MinigameScreen
    BlackjackScreen --> BlackjackDisplay
    BlackjackScreen --> BlackjackRulesDisplay
    BlackjackScreen --> BlackjackActions
```

## How the UI is put together

`BlackjackScreen.createUI()` builds a single entity:

```java
new Entity()
    .addComponent(inventoryComponent)
    .addComponent(new BlackjackDisplay(blackjack, inventoryComponent, this::setSoundEnabled))
    .addComponent(new BlackjackRulesDisplay())
    .addComponent(new BlackjackActions(game))
    .addComponent(new InputDecorator(stage, 10));
```

`BlackjackDisplay` and `BlackjackRulesDisplay` never reference each other. They communicate only through events on the entity they share:

| Event | Fired by | Handled by | Effect |
| --- | --- | --- | --- |
| `blackjackRulesOpened` | `BlackjackRulesDisplay` | `BlackjackDisplay` | Disables Hit, Stand and New Round; holds back the result pop-up |
| `blackjackRulesClosed` | `BlackjackRulesDisplay` | `BlackjackDisplay` | Restores the buttons and shows any waiting result |
| `blackjackTableRaised` | `BlackjackDisplay` | `BlackjackRulesDisplay` | Moves the "i" button back above the table |
| `back` | `BlackjackDisplay` | `BlackjackActions` | Switches to `MINIGAME_SELECT` (see known issue) |

`blackjackTableRaised` exists because components on an entity are created in no fixed order. If the display were created second, its full-screen table would cover the "i" button. The display fires this event after building or raising its table, so the rules layer always ends up on top.

> **Note:** the screen currently creates a stand-in `InventoryComponent` with 100 gold, so Blackjack can be played from the debug terminal. When the story hand-off is added, the player's real inventory will be passed in instead.

## Usage

### Key public methods

| Method | Purpose |
| --- | --- |
| `Blackjack(startingBalance)` | Create a game with the player's current gold |
| `Blackjack(startingBalance, random)` | Create a game with a seeded RNG, for tests |
| `startNewRound()` | Deal two cards each; throws if a round is running, the match is over, or the balance is below the bet |
| `hit()` / `stand()` | Player actions during a round |
| `getLastOutcome()` | Outcome of the round that just ended, or `null` while one is in progress |
| `getPlayerWins()` / `getDealerWins()` | Current match score |
| `getMatchResult()` / `isMatchOver()` | Whether the match has been won or lost |
| `resetMatch()` | Clear the score and hands, and refill the balance to `REFILL_GOLD` |
| `setBalance(gold)` | Sync the balance with the player's inventory gold |

### Example: play a full match

```java
Blackjack game = new Blackjack(10);

while (!game.isMatchOver()) {
  game.startNewRound();
  if (!game.isRoundOver()) {
    if (game.getPlayerTotal() < 17) {
      game.hit();
    }
    if (!game.isRoundOver()) {
      game.stand();
    }
  }
}

if (game.getMatchResult() == Blackjack.MatchResult.PLAYER_WON) {
  // continue the story
} else {
  game.resetMatch(); // score 0 - 0, balance 10
}
```

### Opening Blackjack

* **Debug terminal:** press `F1` and run `blackjackMinigame load`. This switches to `MINIGAME_BLACKJACK`.
* **Story (in progress):** after Cutscene 4. See [#305](https://github.com/UQcsse3200/2026-studio-2/issues/305).

> **Known issue:** Back switches to `MINIGAME_SELECT`, but the minigame select screen has been removed, so `GdxGame.createScreen()` returns `null` and the game is left on an empty screen. Back needs a new destination once the story hand-off is in place.

> The old in-level route through the shop was removed in Sprint 4 ([#310](https://github.com/UQcsse3200/2026-studio-2/issues/310)). `BlackjackOverlay` and `BlackjackOverlayActions` are still created by the level screens, but nothing fires `openBlackjack` any more, so the overlay can't be opened.

## Display features

* **Deal animation:** cards slide from the deck in the order player → Circe → player → Circe. Each card takes 0.3 s, with a 0.15 s gap between cards.
* **Hole card:** Circe's first card stays face down until the player stands.
* **Card sizing:** cards shrink so that a hand never exceeds 700 px wide.
* **Status line:** shows `GOLD`, `STAKE 1` and `SCORE player - Circe`.
* **Result pop-up:** a parchment pop-up after each round shows the result and the score.
  * When the match ends, the title changes to "YOU WIN THE MATCH!" or "YOU LOSE THE MATCH!".
  * After a lost match, its button restarts the match.
* **How to Play:** the "i" button opens the rules on the same parchment, split into *The Match* and *The Cards*.
  * While it's open, the table buttons are disabled.
  * A round result is held back until the rules close.
* **Button states:**
  * Hit and Stand are only active during a round.
  * New Round is disabled during a round, during deal animations, after the match is over, and while the rules are open.
* **Sound:** deal, win and lose effects, plus a SOUND button that also mutes the music.

## Assets

| Asset | File | Sprite |
| --- | --- | --- |
| Card faces | `images/minigames/blackjack/{rank}_{suit}.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/minigames/blackjack/ace_spades.png" width="80"> |
| Card back | `images/minigames/blackjack/card_back.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/minigames/blackjack/card_back.png" width="80"> |
| Table background | `images/minigames/blackjack/blackjack_table_background.png` | |
| Info button | `images/Buttons/info_{up,down}_btn.png` | |
| Controls | `images/Buttons/{back,hit,stand,newRound}_{up,down}_btn.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/Buttons/hit_up_btn.png" width="160"> |
| Background music | `sounds/minigames/blackjack/blackjack-bgm.mp3` | |
| Sound effects | `sounds/minigames/blackjack/{card-deal,win,lose}.mp3` | |

`BlackjackConfig.TEXTURES` lists 64 paths:
- the 52 card faces, generated from every `Suit` and `Rank`;
- the card back;
- 8 control button textures;
- 2 info button textures;
- the table background.

`BlackjackConfig.SOUNDS` lists the 3 sound effects. The music is loaded separately by the screen.

`BlackjackConfig.WIN_REWARD` (one standard arrow) is still defined, but the story-mode display doesn't grant it.

## Testing

70 tests cover Blackjack:

| Test class | Tests | Covers |
| --- | --- | --- |
| `BlackjackTest` | 23 | Hand values and aces; natural, dealer and bust outcomes; each `RoundOutcome` updating score and gold; match ending at 3 wins; losing by running out of gold; `resetMatch()`; illegal state changes |
| `BlackjackDisplayTest` | 13 | UI creation; fixed stake; settling gold by round outcome; no round without inventory or gold; New Round blocked after the match; refill to 10 on restart |
| `BlackjackRulesDisplayTest` | 9 | Opening and closing from the buttons; events fired once; rules text shown; buttons locked while open; "i" button kept above the table; text kept inside the parchment; cleanup on dispose |
| `BlackjackOverlayTest` | 8 | Legacy overlay: requesting pauses the game, only one minigame overlay at a time, music toggle |
| `BlackjackScreenTest` | 7 | Requests the configured textures and sounds, builds the UI entity, music toggle, unloads everything on dispose |
| `BlackjackConfigTest` | 5 | All 64 textures and 3 sounds exist on disk; every card has a sprite |
| `BlackjackOverlayActionsTest` | 2 | `back` closes the overlay |
| `BlackjackMinigameCommandTest` | 2 | `blackjackMinigame load` opens the screen; bad arguments are rejected |
| `BlackjackActionsTest` | 1 | `back` requests `MINIGAME_SELECT` |

Tests that need particular hands pass a seeded `Random` to `Blackjack`, so the results are deterministic.