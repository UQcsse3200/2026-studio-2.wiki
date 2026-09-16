# Blackjack

## Introduction

**Blackjack** is a minigame where the player places a bet, draws cards, and tries to finish
with a hand value closer to 21 than the dealer without going over.

## Key Components

* **Blackjack Logic** - Owns the deck, hands, balance, betting, and round resolution: `Blackjack`.
* **Card** - A card value made from a suit and rank: `Blackjack.Card`.
* **Blackjack Config** - Lists the card, button, background, sound, and reward assets: `BlackjackConfig`.
* **Blackjack Display** - Builds the card table, controls, result panel, and reward handling: `BlackjackDisplay`, extends `UIComponent`.
* **Blackjack Actions** - Returns the player to the minigame select menu: `BlackjackActions`.
* **Blackjack Screen** - Loads the standalone minigame assets and builds its UI entity: `BlackjackScreen`, extends `MinigameScreen`.
* **Blackjack Overlay** - Shows Blackjack over the paused game with music and a blurred backdrop: `BlackjackOverlay`.
* **Overlay Actions** - Closes the overlay rather than changing screen: `BlackjackOverlayActions`.
* **Blurred Backdrop** - Draws the blurred snapshot behind the overlay: `BlurredBackdropDisplay`.
* **Screen Blur** - Captures and blurs the frame the overlay opened on: `ScreenBlur`.

## Game flow

The player first places a bet, then starts a round. The game deals two cards to each hand. The
dealer's first card remains hidden while the player chooses to hit or stand.

```text
placeBet(amount)
        |
 startNewRound()
        |
  deal two cards each
        |
   +----+----+
   |         |
  hit      stand
   |         |
 draw     dealer draws until 17
   |
 bust? ----+---- resolve winner
```

Card totals treat an ace as 11 when possible and as 1 when counting it as 11 would exceed 21.
The player wins a resolved round by having the higher total, by making the dealer bust, or by
getting a natural blackjack. Equal totals are pushes.

## UML Diagram

```mermaid
classDiagram
    class Blackjack {
        -List~Card~ deck
        -List~Card~ playerHand
        -List~Card~ dealerHand
        -Random random
        -int balance
        -int bet
        -boolean roundInProgress
        -boolean roundOver
        -boolean playerWon
        -String resultMessage
        +Blackjack(int startingBalance)
        +Blackjack(int startingBalance, Random random)
        +placeBet(int amount)
        +startNewRound()
        +hit()
        +stand()
        +calculateHandValue(List~Card~) int
        +getPlayerTotal() int
        +getDealerTotal() int
    }

    class Card {
        +Suit suit
        +Rank rank
        +getSuit() Suit
        +getRank() Rank
    }

    class BlackjackConfig {
        +TEXTURES String[]
        +SOUNDS String[]
        +WIN_REWARD ItemType
        +WIN_REWARD_QUANTITY int
    }

    class BlackjackDisplay {
        -Blackjack blackjack
        -InventoryComponent inventory
        +BlackjackDisplay(Blackjack)
        +create()
    }

    class BlackjackActions {
        -GdxGame game
    }

    class BlackjackScreen
    class BlackjackOverlay {
        -Entity overlay
        +request()
        +afterRender()
    }

    class BlackjackOverlayActions {
        -Runnable onClose
    }

    Blackjack "1" *-- "*" Card
    BlackjackConfig ..> Blackjack
    BlackjackDisplay --> Blackjack
    BlackjackDisplay --> BlackjackConfig
    BlackjackScreen --> BlackjackDisplay
    BlackjackScreen --> BlackjackActions
    BlackjackOverlay --> BlackjackDisplay
    BlackjackOverlay --> BlackjackOverlayActions
    BlackjackOverlay --> BlurredBackdropDisplay
    BlackjackOverlay ..> ScreenBlur
```

## Usage

### Key public methods

| Method | Purpose |
| --- | --- |
| `Blackjack(startingBalance)` | Create a game with a starting chip balance |
| `placeBet(amount)` | Set the bet for the next round |
| `startNewRound()` | Deal two cards to the player and dealer |
| `hit()` | Deal one more card to the player |
| `stand()` | Resolve the dealer's turn and the round result |
| `calculateHandValue(cards)` | Calculate a hand total with ace adjustment |
| `getPlayerHand()` | Get a copy of the player's cards |
| `getDealerHand()` | Get a copy of the dealer's cards |
| `isRoundInProgress()` | Check whether the player can hit or stand |
| `isRoundOver()` | Check whether a result is available |
| `getResultMessage()` | Get the latest result text |
| `getBalance()` | Get the current chip balance |

### Example usage

```java
Blackjack game = new Blackjack(100);

game.placeBet(10);
game.startNewRound();

if (game.isRoundInProgress()) {
  if (game.getPlayerTotal() < 17) {
    game.hit();
  } else {
    game.stand();
  }
}

String result = game.getResultMessage();
```

### Opening Blackjack

The standalone screen creates a game with a balance of 100 and adds `BlackjackDisplay`,
`BlackjackActions`, and `InputDecorator` to its UI entity. The main game uses `BlackjackOverlay`
instead. Calling `request()` pauses the game, and `afterRender()` captures the current frame,
loads the Blackjack resources, and registers the overlay. Closing it stops and unloads the music
and resumes the game.

## Rules and rewards

* Bets must be greater than zero and cannot exceed the current balance.
* A round must have a valid bet before it can start.
* A player bust immediately loses the bet.
* A dealer bust awards the bet to the player.
* A player win awards the configured inventory reward once per round.
* Natural blackjacks are resolved immediately after the initial deal.
* A push changes neither the balance nor the winner state.

The configured reward is one `ItemType.ARROW`:

```java
public static final ItemType WIN_REWARD = ItemType.ARROW;
public static final int WIN_REWARD_QUANTITY = 1;
```

## Assets

| Asset | File | Sprite |
| --- | --- | --- |
| Card faces | `images/minigames/blackjack/{rank}_{suit}.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/minigames/blackjack/ace_spades.png" width="80"> |
| Card back | `images/minigames/blackjack/card_back.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/minigames/blackjack/card_back.png" width="80"> |
| Background | `images/minigames/blackjack/god_of_wind_background.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/minigames/blackjack/god_of_wind_background.png" width="160"> |
| Background music | `sounds/minigames/blackjack/blackjack-bgm.mp3` | |
| Card deal sound | `sounds/minigames/blackjack/card-deal.mp3` | |
| Win sound | `sounds/minigames/blackjack/win.mp3` | |
| Lose sound | `sounds/minigames/blackjack/lose.mp3` | |
| Controls | `images/Buttons/{back,hit,stand,newRound}_{up,down}_btn.png` | <img src="https://raw.githubusercontent.com/UQcsse3200/2026-studio-2/main/source/core/assets/images/Buttons/back_up_btn.png" width="160"> |

`BlackjackConfig.TEXTURES` contains 62 paths: 52 card faces, the card back, eight control
textures, and the background. The card paths are generated from every `Suit` and `Rank` value,
so adding a card rank or suit requires no separate card list in the configuration.

## Testing

`BlackjackTest` covers the logic without a rendering context:

* Initial balance, bet, hands, and round state
* Two-card dealing for a new round
* Player hits and bust resolution
* Dealer drawing until at least 17 or bust
* Ace scoring, including soft totals
* Winner state matching the resolved result over repeated seeded games
* Winner state reset between rounds

`BlackjackConfigTest` guards the resource contract:

* Every configured texture exists
* Every suit/rank combination has a card sprite
* Shared card and button textures are present
* The configured inventory reward can be added

`BlackjackOverlayActionsTest` covers the overlay close path:

* The `back` event runs the close callback
* Nothing runs before the event is triggered