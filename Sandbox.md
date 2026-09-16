## Overview

The **Sandbox** is a dedicated developer testing environment designed to support the development, integration, and verification of the game's inventory and item systems.

During development, testing individual items directly in the normal game can be inefficient because developers may need to repeatedly progress through gameplay, locate specific items, or recreate particular conditions before they can test a feature.

The sandbox addresses this problem by providing a controlled map where developers can quickly access the existing item types and verify their behaviour without depending on normal game progression.

It is primarily intended as a **development and integration testing tool**, rather than a normal gameplay level.
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/d01397d1-68a6-4529-bb41-a279cd727e34" />
---

## Purpose

The sandbox provide a central environment for rapidly testing inventory-related features.

Its main objectives are to:

* Provide quick access to existing item types.
* Allow newly implemented items to be tested.
* Make visual and behavioural defects easier to identify.
* Support integration testing between the inventory system and features developed by other teams.
* Provide a reusable environment that can be extended when new items or related systems are introduced.

This is particularly useful during sprint development, where multiple developers may introduce new items or modify existing inventory behaviour simultaneously.

---

## Accessing the Sandbox

The sandbox can be accessed directly from the game's **Main Menu** using the dedicated **Sandbox** button.

Selecting this button loads the sandbox environment instead of starting the normal game.

The direct entry point allows developers and reviewers to test inventory functionality without progressing through the standard gameplay flow.

---

## Sandbox Layout

The sandbox uses a deliberately simple layout so that developers can focus on testing items rather than navigating a normal game level.

The environment contains:

* A player spawn location.
* A simple game platform used as the testing surface.
* One instance or stack of every existing `ItemType`.
* Items positioned in a predictable order for easier identification and testing.

Items are arranged from **left to right in ascending `ItemType.getId()` order**.
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/51f5160c-291f-4dfb-8235-cbcddde4268f" />
This deterministic layout makes the sandbox easier to maintain and allows developers to locate specific items consistently between test sessions.

---

## Item Testing

The sandbox is intended to provide a fast workflow for testing item implementations.

A typical testing process is:

1. Launch the game.
2. Select **Sandbox** from the main menu.
3. Locate the required item in the sandbox.
4. Pick up or interact with the item.
5. Test its inventory behaviour and associated functionality.
6. Observe whether its visual representation and gameplay behaviour match the expected implementation.
7. Report or fix any defects discovered during testing.

For newly implemented items, the sandbox can also be used as an integration checkpoint before the feature is merged into the main branch.

---

## Testing Use Cases

The sandbox can support several common development scenarios.

### Item Behaviour Testing

Items with gameplay effects can be tested without first obtaining them through normal gameplay.

Examples include:

* Weapons.
* Consumable items.
* Special arrows.
* Health or movement-related items.
* Other inventory-driven gameplay effects.

### Integration Testing

The sandbox can also support features that interact with the inventory system.

For example, other teams may need to verify:

* Player animations associated with items.
* UI behaviour.
* Item images and icons.
* Inventory interactions.
* Gameplay mechanics that consume or modify items.

This makes the sandbox useful for cross-team integration work in addition to inventory development.

---

## Cross-Team Usage

Although the sandbox was initially developed for the inventory system, it can also serve as a shared testing environment when another team's feature directly interacts with inventory functionality.

For example, developers from the Player or UI teams may use the sandbox to verify how their features behave with particular items without reproducing the required game state manually.

When an integration issue is discovered, the sandbox provides a reproducible environment that both teams can use when investigating the problem.

This helps reduce ambiguity when reporting bugs because developers can reproduce the issue from the same starting environment.

---

## Scope

The sandbox is intentionally kept small and focused.

Its purpose is to provide a predictable environment for testing inventory items and closely related integrations. It is **not intended to reproduce the complete game environment**.

The current sandbox therefore does not require unrelated gameplay systems such as:

* Enemies.
* NPCs.
* Trees.
* Additional hazards.
* Normal level progression.
* Unrelated testing zones.
* Additional player-stat interfaces.

Keeping the environment minimal reduces dependencies on other systems and makes inventory-related defects easier to isolate.

---

## Design Considerations

### Deterministic Item Placement

Items are positioned according to their `ItemType` ID rather than being manually arranged in an arbitrary order.

This provides a predictable layout and reduces maintenance complexity as the inventory system evolves.

### Isolation from Normal Gameplay

The sandbox is accessed independently from normal gameplay.

This separation prevents testing-specific content from interfering with the standard player experience while still allowing developers to use the same underlying gameplay systems.

### Maintainability

The sandbox is designed as reusable development infrastructure rather than a one-off testing level.

As additional `ItemType` implementations are introduced, the sandbox should continue to provide developers with a central location for verifying them.

---

## Development Workflow

The sandbox can be incorporated into the inventory development workflow as follows:

**Implementation → Sandbox Testing → Bug Identification → Fix / Collaboration → Review → Integration**

When a developer implements or modifies an inventory-related feature, the sandbox provides an immediate environment for manual verification.

If the testing process exposes an issue originating from another system, the relevant team can be contacted and the sandbox can be used as the shared reproduction environment.

This workflow supports both feature development and cross-team debugging.

---

## Limitations

The sandbox is primarily intended for **manual developer testing**.

It does not replace automated unit or integration tests. Automated tests should still be used where behaviour can be reliably verified programmatically.

The sandbox is particularly valuable for behaviour that benefits from direct observation, including:

* Visual item placement.
* Player-item interaction.
* Inventory UI behaviour.
* Gameplay effects.
* Cross-system interactions.

Therefore, the sandbox should be considered complementary to the project's automated testing infrastructure.

---

## Future Development

The sandbox can be extended as the game's inventory system evolves.

Potential extensions include supporting newly introduced item categories or additional integration-testing requirements. However, additional functionality should only be introduced when it directly contributes to testing or debugging.

Maintaining a focused scope is important so that the sandbox remains simple, predictable, and useful for developers.
