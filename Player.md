# Player — Team 5

## Introduction

Team 5 develops the player’s movement, grapple, combat, health and sprite-animation systems. This overview connects the wiki’s existing player pages; it does not replace their detailed documentation.

### Reviewed Implementation Status

Reviewed **15 September 2026**. Main is [`9fa2e67`](https://github.com/UQcsse3200/2026-studio-2/commit/9fa2e67b763ba3f5b70b9551c616bc04e6e31603); [PR #145 — Advanced Player Mechanics + Bug Fixes](https://github.com/UQcsse3200/2026-studio-2/pull/145) is open at [`594edee`](https://github.com/UQcsse3200/2026-studio-2/commit/594edee4b70338f7754bb469b87a416310fe02cc).

| Area | Merged main | Additional implementation in open PR #145 |
| --- | --- | --- |
| Movement | Walk, sprint, grounded jump and air control | Dash/recovery and revised jump handling |
| Grapple | Projectile attachment, fixed-length joint and swing | Saved-damping restoration, persistent terrain bends, W/S climbing/descent |
| Combat | Inventory-selected arrow variants, weapon abstraction, melee and projectile damage | Charged bow and ammunition rejection fixes |
| Health | Damage/i-frames, HUD events and death/loss integration | Compatibility with newer action/animation states |
| Animations | Idle/walk/sprint/jump/hurt/death/sleep | Melee/dash/bow sequence and sprite anchors |
| Tests | Existing input, combat, health and grapple coverage | Mockito combat regressions, bow/animation tests and new grapple geometry/climb tests |

The wrapping/climbing commits were added after the earlier `37e5ee4` review. They are now implemented in the submission source, but not merged or manually verified here. Test counts recorded for earlier revisions are not claimed for this newer head.

## Controls

| Input | Action |
| --- | --- |
| A/D or Left/Right | Horizontal movement; pump swing while attached |
| Shift | Sprint; PR #145 also attempts dash on press |
| Space | Ground jump or boosted grapple release |
| W/S | PR #145: climb/descend while attached |
| Left click | Aimed melee |
| E | Use selected item once per press; immediate combat-arrow shot |
| Right click | Selected arrow; PR #145 combat arrows charge until release |
| Hold/release right click with rope arrow | Keep grapple active / detach |
| 1–9, comma/period | Select slot, previous/next item |
| F / B / R / Forward Delete | Interact, backpack, drop selected stack, delete selected stack |

Number keys select slots rather than fixed arrow types. Q cycling and an S ledge-drop action are not current bindings.

## Architecture

```mermaid
flowchart TD
    Factory["PlayerFactory"] --> Input["Keyboard input"]
    Factory --> Actions["PlayerActions / physics"]
    Factory --> Combat["Item use / weapons / projectiles"]
    Factory --> Grapple["Grapple components"]
    Factory --> Health["CombatStatsComponent"]
    Factory --> Visuals["Animation and HUD components"]
```

`PlayerFactory` assembles the player entity. Input emits requests; movement, combat and grapple components apply behaviour; health and animation events connect gameplay to presentation. Each subsystem page explains its own component responsibilities.

### Subsystem Documentation

- [Player Movement](Player-Movement): walking, sprint, jumping and pending dash.
- [Player Grappling](Player-Grappling): attachment, swinging and pending wrapping/climbing.
- [Player Attack System](Player-Attack-System): bow, melee, ammunition, weapon abstraction and combat regression testing.
- [Animations](Animations): player sprite/controller states, including the pending charged bow.
- [Player Health and Damage](Player-Health-and-Damage): damage, i-frames, hitbox and player death.
- [Player HUD](Player-HUD) and [HUD Test Plan](Player-HUD-Test-Plan): collaborating UI system.
- [Player inventory](Player-inventory) and [Item System](Item-System): collaborating item/inventory documentation, including branch-specific work.

The older [Player Movement and Grappling](Player-Movement-and-Grappling) URL remains available and consistent with the grapple page.

## Player System Lifecycle

1. The factory attaches the player components and configured combat stats.
2. Input routes movement, attack, item-use and grapple requests to their components.
3. Physics/projectiles resolve movement and contact; combat stats publish accepted damage and health changes.
4. Animation/HUD listeners update presentation; player death completes through the animation-to-loss event flow.

Subsystem-specific timing and tuning values are documented on the linked feature pages.

## Testing

Input, movement/grapple, weapons, projectiles, health and animation have component tests. The [attack page](Player-Attack-System#testing) records the Mockito combat integration scope and revision-bound results; the [HUD test plan](Player-HUD-Test-Plan) covers visual checks. New wrapping/climbing tests were read, not rerun, for the `594edee` documentation snapshot.

## Known Limitations

PR #145 is not merged at the reviewed revision. Its latest integrated gameplay was not manually verified here. Source-identified melee, animation and grapple constraints remain on the relevant feature pages; a passing historical test run is not evidence for every later addition.

## Relevant Development Links

| PR | Work | Status at review |
| --- | --- | --- |
| [#57](https://github.com/UQcsse3200/2026-studio-2/pull/57) | Combined movement, grapple and ranged attack | Merged |
| [#67](https://github.com/UQcsse3200/2026-studio-2/pull/67) | Player sprites/animations | Merged |
| [#69](https://github.com/UQcsse3200/2026-studio-2/pull/69) | Health/i-frames/death | Merged |
| [#126](https://github.com/UQcsse3200/2026-studio-2/pull/126) | Projectile/grapple/weapon updates | Merged |
| [#131](https://github.com/UQcsse3200/2026-studio-2/pull/131) | Test fixes | Merged |
| [#134](https://github.com/UQcsse3200/2026-studio-2/pull/134) | Animation update | Merged |
| [#145](https://github.com/UQcsse3200/2026-studio-2/pull/145) | Combined advanced mechanics and fixes | Open |
| [#84](https://github.com/UQcsse3200/2026-studio-2/pull/84) | Earlier alternative ranged/animation branch | Open; not the reference implementation here |

The original ranged PR [#46](https://github.com/UQcsse3200/2026-studio-2/pull/46) was superseded by #57. [Player Features #7](https://github.com/UQcsse3200/2026-studio-2/issues/7) and subsystem issues track plans; source and merged PRs establish implementation status.

## Contribution Attribution

The team comprises Dhiren Malik (`deerainn`), Darcy Franklin (`DarcyMF`), Rohan Shirkhedkar (`Rohanator2314`), Tristan Sheedy (`TristanUniCoding`), Josiah Enns (`Jjmenns`) and Aryan Bhatia ([`AryanBhatia006`](https://github.com/AryanBhatia006)).

- Dhiren: initial ranged projectiles/abstraction, player-system integration, ammunition fix and Mockito combat regression tests.
- Darcy: movement/grapple/swing, projectile improvements, weapon-coordinator refactor, melee logic and related tests.
- Rohan: player health/i-frames/death integration, camera/SOLID-layer integration, and the new rope wrapping/persistence/climbing commits.
- Tristan: player sprites, locomotion/death animations, charged bow, damping restoration and submission integration.
- Josiah: hurt/earlier bow animation work, later melee/dash/air-dash assets and animation-anchor integration.

Dash mechanics commits record `abhatia1be24-bit` as author. Aryan’s confirmed account is `AryanBhatia006`; those handles are not assumed equivalent. Credits follow verified history rather than assigning every change to the PR submitter. Inventory, HUD, terrain and enemy death integrations include other teams’ work and retain their authorship.
