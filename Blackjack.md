# Blackjack

## Introduction

**Blackjack** is a card-based minigame where the player competes against a dealer to make a hand total as close to 21 as possible without exceeding it.

The player can start a round, draw another card with **Hit**, or finish their turn with **Stand**. The dealer then draws until their total is at least 17.

## Key Components

- **Game Logic** — Owns the deck, hands, betting state, scoring, and round outcomes: `Blackjack`.
- **Card Model** — `Blackjack.Card` stores a card's `Suit` and `Rank`.
- **Card Enums** — `Blackjack.Suit` and `Blackjack.Rank` define the four suits, thirteen ranks, and each rank's value.
- **Blackjack Display** — Builds and refreshes the card table UI: `BlackjackDisplay`, extends `UIComponent`.
- **Blackjack Actions** — Returns the player to the minigame select screen: `BlackjackActions`.
- **Blackjack Screen** — Loads all card assets and creates the UI entity: `BlackjackScreen`, extends `MinigameScreen`.

# Implementation

## Cards and deck

A `Card` combines one of four suits with one of thirteen ranks:

```java
public static class Card {
  private final Suit suit;
  private final Rank rank;
}
```

At the start of every round, `Blackjack` recreates and shuffles a standard 52-card deck. Cards are dealt by removing the final card in the shuffled list.

```text
4 suits × 13 ranks = 52 cards
```

The deck is also recreated and reshuffled if it runs out of cards during play.

## Card values

| Rank | Value |
| --- | --- |
| Two to Ten | Face value |
| Jack, Queen, King | 10 |
| Ace | 11, or 1 when needed to avoid busting |

`calculateHandValue()` starts each ace at 11, then reduces aces by 10 one at a time while the hand exceeds 21. This allows hands such as Ace + Nine + Ace to correctly total 21.

```java
while (total > 21 && aces > 0) {
  total -= 10;
  aces--;
}
```

## Round flow

The player must place a valid bet before beginning a round.

```text
New Round
  └── Shuffle a new deck
      └── Deal two cards to player and dealer
          ├── Natural blackjack? Resolve immediately
          └── Otherwise, player chooses Hit or Stand
              ├── Hit: deal one player card
              │   └── Player total > 21: player busts
              └── Stand: dealer draws while total < 17
                  └── Compare hands and resolve the outcome
```

During an active round, the dealer's first card is shown face-down. Once the round ends, all dealer cards are revealed.

## Outcomes and balance

A round changes the balance by the current bet.

| Outcome | Result |
| --- | --- |
| Player busts | Balance decreases by the bet |
| Dealer busts | Balance increases by the bet |
| Player total is higher | Balance increases by the bet |
| Dealer total is higher | Balance decreases by the bet |
| Equal totals | Push; balance is unchanged |
| Player natural blackjack | Balance increases by the bet |
| Dealer natural blackjack | Balance decreases by the bet |
| Both have natural blackjack | Push; balance is unchanged |

A natural blackjack is checked immediately after the initial two cards are dealt.

## UI layout

`BlackjackDisplay` builds a Scene2D `Table` containing the dealer area, player area, result text, balance and bet text, and control buttons.

```text
BlackjackDisplay
├── Dealer
│   ├── dealer cards
│   └── dealer total
├── Player
│   ├── player cards
│   └── player total
├── result message
├── balance and bet
└── controls
    ├── New Round
    ├── Hit
    ├── Stand
    └── Back
```

Each card is rendered as a `100 × 145` image. Textures use nearest-neighbour filtering to preserve the pixel-art appearance.

## UML Diagram

```mermaid
classDiagram
    class BlackjackScreen {
        +getTextures() String[]
        #createUI() Entity
    }

    class BlackjackDisplay {
        -Blackjack blackjack
        -Table dealerCards
        -Table playerCards
        +create()
        -refresh()
    }

    class BlackjackActions {
        -GdxGame game
        +create()
        -onBack()
    }

    class Blackjack {
        -List~Card~ deck
        -List~Card~ playerHand
        -List~Card~ dealerHand
        -int balance
        -int bet
        -boolean roundInProgress
        -boolean roundOver
        -String resultMessage
        +placeBet(int)
        +startNewRound()
        +hit()
        +stand()
        +calculateHandValue(List~Card~) int
    }

    class Card {
        -Suit suit
        -Rank rank
        +getSuit() Suit
        +getRank() Rank
    }

    class Suit {
        <<enumeration>>
        HEARTS
        DIAMONDS
        CLUBS
        SPADES
    }

    class Rank {
        <<enumeration>>
        TWO
        THREE
        FOUR
        FIVE
        SIX
        SEVEN
        EIGHT
        NINE
        TEN
        JACK
        QUEEN
        KING
        ACE
    }

    BlackjackScreen --> BlackjackDisplay
    BlackjackScreen --> BlackjackActions
    BlackjackDisplay --> Blackjack
    Blackjack *-- Card
    Card --> Suit
    Card --> Rank
```

# Usage

## Key Public Methods

| Method | Purpose |
| --- | --- |
| `Blackjack(startingBalance)` | Create a game with the supplied starting balance |
| `Blackjack(startingBalance, random)` | Create a game with an injected `Random`, primarily for deterministic testing |
| `placeBet(amount)` | Set the bet before a round begins |
| `startNewRound()` | Reset, shuffle, and deal a new round |
| `hit()` | Deal one additional card to the player |
| `stand()` | End the player's turn and resolve the dealer's turn |
| `calculateHandValue(cards)` | Calculate a hand total with ace adjustment |
| `getPlayerHand()` / `getDealerHand()` | Return immutable copies of the current hands |
| `getPlayerTotal()` / `getDealerTotal()` | Return the total for a current hand |
| `getBalance()` / `getBet()` | Return the player's balance or round bet |
| `isRoundInProgress()` / `isRoundOver()` | Return the current round state |
| `getResultMessage()` | Return the latest outcome message |

## Example usage

```java
Blackjack blackjack = new Blackjack(100);

blackjack.placeBet(10);
blackjack.startNewRound();

if (blackjack.getPlayerTotal() < 17) {
  blackjack.hit();
} else {
  blackjack.stand();
}

System.out.println(blackjack.getResultMessage());
System.out.println("Balance: $" + blackjack.getBalance());
```

## Changing the initial balance or default bet

The starting balance is configured when `BlackjackScreen` creates the game:

```java
Blackjack blackjack = new Blackjack(100);
```

The display assigns the `$10` default bet when the player presses **New Round** before any bet has been set:

```java
if (blackjack.getBet() == 0) {
  blackjack.placeBet(10);
}
```

# Assets

All card textures are stored in `source/core/assets/images/minigames/blackjack/`.

| Asset | File pattern |
| --- | --- |
| Number cards | `{rank}_{suit}.png`, for example `10_hearts.png` |
| Face cards | `jack_{suit}.png`, `queen_{suit}.png`, `king_{suit}.png` |
| Aces | `ace_{suit}.png` |
| Face-down dealer card | `card_back.png` |

Supported suits are `hearts`, `diamonds`, `clubs`, and `spades`.

# Testing

`BlackjackTest` covers the logic that does not require a rendering context:

- A new game has the specified starting balance, no bet, empty hands, and no active round.
- Starting a round after placing a bet deals two cards to both the player and dealer.
- Hitting adds a card to the player's hand and ends the round if the player busts.
- Standing makes the dealer draw until their total is at least 17, then resolves the round.
- Ace scoring correctly treats aces as either 11 or 1; for example, Ace + Nine + Ace totals 21.