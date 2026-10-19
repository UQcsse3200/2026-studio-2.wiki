# Player — Team 5

## Introduction

Team 5 develops the player’s movement, grapple, combat, health and sprite-animation systems. This overview connects the wiki’s existing player pages; it does not replace their detailed documentation.

### Reviewed Implementation Status

Reviewed against merged `main` revision [`0d53c1fa`](https://github.com/UQcsse3200/2026-studio-2/commit/0d53c1faa19950fd67c67912264fb5aa304607c3), 19 October 2026.

Sprint 4 focuses on polishing the existing player systems. [PR #247](https://github.com/UQcsse3200/2026-studio-2/pull/247) and [PR #281](https://github.com/UQcsse3200/2026-studio-2/pull/281) integrate the player fixes, additional regression tests and shared quality improvements tracked in [issue #252](https://github.com/UQcsse3200/2026-studio-2/issues/252).

| Area | Sprint 4 improvements |
| --- | --- |
| Movement | Correct handling of equivalent held keys; movement-state cleanup during death and revival |
| Combat | Charge cancellation during interruptions, melee reset and precise delayed-attack timing |
| Grapple | Anchor validation, failed-hook retraction and charge/projectile/rope cleanup |
| Animation | Action-priority handling, interruption recovery and revival reset |
| Audio | Jump sounds follow accepted jumps; rejected attempts remain silent |
| Arrow selection | Safe ammunition-depletion fallback without recursive inventory-selection events |
| Integration | Compatibility with checkpoint restart, inventory selection, shops and screen transitions |

Sprint 3 implementation history remains documented through [PR #196](https://github.com/UQcsse3200/2026-studio-2/pull/196), [PR #211](https://github.com/UQcsse3200/2026-studio-2/pull/211) and [PR #229](https://github.com/UQcsse3200/2026-studio-2/pull/229).

## Controls

| Input | Action |
| --- | --- |
| A/D or Left/Right | Move horizontally; pump the swing while attached |
| Shift | Sprint; attempt a dash on press |
| Space | Jump from the ground or release the grapple with an upward boost |
| W/S while attached | Climb or descend the rope |
| S | Request a drop through a one-way ledge |
| Left click | Melee attack in the player’s facing direction |
| E | Use the selected item; fire a selected combat arrow immediately |
| Hold/release right click with a combat arrow | Charge and fire the bow |
| Hold/release right click with a rope arrow | Charge and fire the grapple |
| Q | Draw and play the instrument |

Grapple attachment persists after right click is released. Another action or pausing puts the instrument away. Item selection remains the inventory system’s responsibility.

## Architecture

`PlayerFactory` assembles the player’s components. Input produces requests, gameplay components determine whether to accept them, and presentation components display the resulting state.

| Component | Responsibility | Integration boundary |
| --- | --- | --- |
| `KeyboardPlayerInputComponent` | Translate controls into action requests | Does not apply damage or movement physics |
| `PlayerActions` | Movement, jumping, dash and airborne state | Reads physics state and emits movement-state events |
| `ItemUseComponent` | Route selected items and coordinate ammunition use | Connects inventory to weapons, grappling and consumables |
| `WeaponComponent` / `BowComponent` | Coordinate the primary weapon and implement bow behaviour | Delegate projectile construction to `ProjectileFactory` |
| `MeleeComponent` | Accept swings, identify targets and apply damage | Reads facing from `PlayerActions`; publishes swing and hit events |
| `GrappleComponent` | Manage charging, attachment, rope paths and climbing | Connects projectile contact to player physics |
| `PlayerAnimationController` | Select animation states | Responds to gameplay events rather than determining damage |

Extensions should preserve these boundaries. For example, melee presentation follows an accepted swing rather than a raw click, because a request can be rejected during cooldown.

```mermaid
classDiagram
    class PlayerFactory
    class KeyboardPlayerInputComponent
    class PlayerActions
    class ItemUseComponent
    class InventoryComponent
    class WeaponComponent
    class BowComponent
    class MeleeComponent
    class GrappleComponent
    class CombatStatsComponent
    class PlayerAnimationController
    class PlayerSoundComponent

    PlayerFactory ..> PlayerActions : assembles
    PlayerFactory ..> CombatStatsComponent : configures
    PlayerFactory ..> PlayerAnimationController : assembles
    PlayerFactory ..> PlayerSoundComponent : assembles
    KeyboardPlayerInputComponent ..> PlayerActions : movement requests
    KeyboardPlayerInputComponent ..> ItemUseComponent : item-use requests
    KeyboardPlayerInputComponent ..> MeleeComponent : attack requests
    ItemUseComponent ..> InventoryComponent : selection and ammunition
    ItemUseComponent ..> WeaponComponent : weapon use
    ItemUseComponent ..> GrappleComponent : grapple requests
    WeaponComponent ..> BowComponent : coordinates bow
    PlayerActions ..> GrappleComponent : attached movement
    PlayerActions ..> PlayerAnimationController : movement events
    PlayerActions ..> PlayerSoundComponent : accepted-jump event
    CombatStatsComponent ..> PlayerAnimationController : hurt and death events
    CombatStatsComponent ..> PlayerSoundComponent : damage feedback
```

The diagram shows selected dependencies. Event-based connections do not imply direct method calls.

### Integration

| Component boundary | Integration requirement |
| --- | --- |
| Input and movement | Derive movement from all held physical keys. Release held gameplay input when menus or shops interrupt control. |
| Gameplay and audio | Use accepted-action events when feedback depends on an action succeeding. Jump audio listens to `jumpAccepted`. |
| Inventory and weapons | Keep the selected inventory slot as the source of item selection. The arrow wheel selects a slot rather than firing the weapon directly. |
| Player and checkpoints | The active game area controls relocation. Player components clear their transient action state through lifecycle events. |
| Player and screens | Use `PlayerSnapshot` when a screen transition creates a replacement player. |
| Combat and presentation | Health, hurt and death events drive feedback. Animation selection does not determine damage immunity or whether an attack hits. |

### Subsystem Documentation

- [Player Movement](Player-Movement): walking, sprint, jumping and dash.
- [Player Grappling](Player-Grappling): attachment, swinging and wrapping/climbing.
- [Player Attack System](Player-Attack-System): bow, melee, ammunition, weapon abstraction and combat regression testing.
- [Animations](Animations): player sprite/controller states, including the charged bow.
- [Player Health and Damage](Player-Health-and-Damage): damage, i-frames, hitbox and player death.
- [Player HUD](Player-HUD) and [HUD Test Plan](Player-HUD-Test-Plan): collaborating UI system.
- [Player inventory](Player-inventory) and [Item System](Item-System): collaborating item/inventory documentation, including branch-specific work.

- [Arrow Selection Wheel](Arrow-Selection-Wheel): arrow selection, availability and inventory synchronization.
- [Player Snapshot System](PlayerSnapshot--Saving-System): transferring player state between screens.
- [Sound Effects](Sound-Effects): event-driven audio and shared volume handling.

The older [Player Movement and Grappling](Player-Movement-and-Grappling) page records the previous implementation. Use [Player Grappling](Player-Grappling) for the current behaviour.

## Player System Lifecycle

1. The factory attaches the player components and configured combat stats.
2. Input routes movement, attack, item-use and grapple requests to their components.
3. Physics/projectiles resolve movement and contact; combat stats publish accepted damage and health changes.
4. Animation/HUD listeners update presentation; player death completes through the animation-to-loss event flow.

Subsystem-specific timing and tuning values are documented on the linked feature pages.

## Testing

Verification at `0d53c1fa` passed **1,815 project tests**, with no failures, errors or skipped tests.

| Player-feature coverage | Covered / total | Percentage |
| --- | ---: | ---: |
| Lines | 2,965 / 3,019 | 98.21% |
| Branch outcomes | 1,446 / 1,502 | 96.27% |
| Combined line and branch counters | 4,411 / 4,521 | 97.57% |

These figures aggregate 40 player-feature source files using the local JaCoCo report. Ownership follows feature responsibilities; shared infrastructure and collaborating inventory/map components are counted separately.

PR #281 reported **100% coverage on new code**, zero new issues and zero duplication on new code. This describes the PR's changes, not total player-system coverage.

Run from `source` using Java 21:

```bash
./gradlew test jacocoTestReport
./gradlew formatCheck
```

Manual testing was reported for the player-fix work. Final integrated gameplay checks should record the tested revision, scenario, result and any resulting change. Automated coverage does not establish animation alignment, responsiveness or behaviour across every terrain layout.

### Gameplay Regression Scenarios

| Scenario | Expected result |
| --- | --- |
| Hold A and Left Arrow, then release either key | Movement continues while the remaining equivalent key is held. |
| Attempt accepted and rejected jumps | Accepted jumps play one jump sound; rejected attempts remain silent. |
| Interrupt movement or charging with a menu/shop | Held gameplay input is released and no obsolete charge fires on return. |
| Use the final arrow, then deliberately select a potion or rope | Depletion fallback is safe and preserves deliberate non-arrow selection. |
| Fire valid, too-close and low grapple shots | Valid anchors attach; rejected hooks retract without stale rope state. |
| Die during dash, melee, bow charge or grapple activity | Restart has no stale action, charge or presentation state. |
| Restart from a checkpoint with maximum health 10 | Checkpoint progress remains and health becomes 8. |
| Transition between a level and minigame | Health, gold and inventory restore as intended. |
| Collect gold near a shop or while paused | Automatic collection obeys shop and pause restrictions. |
| Use bow, melee, dash and hurt animations while grappling | Active action feedback remains visible and recovers to the correct movement pose. |

### Historical Verification

PR #196 expanded regression coverage across input, movement, combat, projectiles, grappling, animation, player assembly and rendering. Verification at [`41b257f`](https://github.com/UQcsse3200/2026-studio-2/commit/41b257fd82296f7da1c4f83a1ea0ebbffc18f68d) passed **731 project tests** and `formatCheck`.

PR #211 reports **941 passing tests**, while #229 reports **950 passing tests** alongside manual gameplay checks. These totals describe separate tested revisions and must not be added together or presented as a test result for their final integration.

## Design Changes

| Problem | Change | Reason |
| --- | --- | --- |
| Rejected jumps could play audio | Added accepted-jump feedback | Sound now represents a jump that gameplay accepted. |
| Releasing one movement alias could stop another held alias | Track physical keys before calculating direction | Equivalent controls remain consistent when used together. |
| Arrow fallback could recursively change inventory selection | Separate selection synchronization from depletion fallback | Avoid re-entering selection callbacks and preserve deliberate potion/rope selections. |
| Interrupted actions could retain stale state | Reset action state during cancellation, death and revival | Prevent old movement, charges or animation state carrying into the next attempt. |
| Numeric conversions produced conflicting findings | Use appropriate calculation and timing types | Preserve precision without redundant casts. |

## Cross-Team Quality Improvements

The numeric-conversion cleanup addressed 72 findings across the project: 70 `int`-to-`float` conversions and two `long`-to-`float` conversions.

| Feature area | Findings addressed |
| --- | ---: |
| Team 1 — Enemy | 2 |
| Team 2 — Item/Inventory | 0 |
| Team 3 — UI | 24 |
| Team 4 — Map | 41 |
| Team 5 — Player | 4 |
| Team 6 — Minigame | 0 |
| Shared rendering | 1 |
| **Total** | **72** |

This groups affected components by feature responsibility. It does not assign authorship of the original warnings. Player HUD code also overlaps with the UI team.

PR #281 additionally integrates Josiah's shared quality improvements. Existing component and cross-team authorship remains credited.

## Known Limitations

Automated checks do not establish every visual or gameplay combination. See [Animations](Animations#known-limitations) and [Player Grappling](Player-Grappling#known-limitations) for presentation and terrain constraints. Historical PR #145 reports predate the Sprint 3 changes and should not be treated as verification of the current implementation.

## Relevant Development Links

| PR | Work | Status at review |
| --- | --- | --- |
| [#57](https://github.com/UQcsse3200/2026-studio-2/pull/57) | Combined movement, grapple and ranged attack | Merged |
| [#67](https://github.com/UQcsse3200/2026-studio-2/pull/67) | Player sprites/animations | Merged |
| [#69](https://github.com/UQcsse3200/2026-studio-2/pull/69) | Health/i-frames/death | Merged |
| [#126](https://github.com/UQcsse3200/2026-studio-2/pull/126) | Projectile/grapple/weapon updates | Merged |
| [#131](https://github.com/UQcsse3200/2026-studio-2/pull/131) | Test fixes | Merged |
| [#134](https://github.com/UQcsse3200/2026-studio-2/pull/134) | Animation update | Merged |
| [#145](https://github.com/UQcsse3200/2026-studio-2/pull/145) | Combined advanced mechanics and fixes | Merged |
| [#84](https://github.com/UQcsse3200/2026-studio-2/pull/84) | Earlier alternative ranged/animation branch | Closed without merge; historical alternative implementation |

The original ranged PR [#46](https://github.com/UQcsse3200/2026-studio-2/pull/46) was superseded by #57. [Player Features #7](https://github.com/UQcsse3200/2026-studio-2/issues/7) and subsystem issues track plans; source and merged PRs establish implementation status.

| PR | Work |
| --- | --- |
| [#196](https://github.com/UQcsse3200/2026-studio-2/pull/196) | Regression coverage, collision fixes, maintainability and Sonar coverage reporting |
| [#211](https://github.com/UQcsse3200/2026-studio-2/pull/211) | Charged grapple, rope physics, flight wrapping and corner climbing |
| [#229](https://github.com/UQcsse3200/2026-studio-2/pull/229) | Movement, melee and animation overhaul |

| PR | Sprint 4 work | Status at review |
| --- | --- | --- |
| [#247](https://github.com/UQcsse3200/2026-studio-2/pull/247) | Player bug fixes and regression coverage | Merged |
| [#281](https://github.com/UQcsse3200/2026-studio-2/pull/281) | Player/minigame fixes, coverage and shared quality improvements | Merged |

[Issue #252](https://github.com/UQcsse3200/2026-studio-2/issues/252) records the player fixes and subsequent quality work.

## Contribution Attribution

The Sprint 3 and Sprint 4 team comprises Dhiren Malik (`deerainn`), Darcy Franklin (`DarcyMF`), Rohan Shirkhedkar (`Rohanator2314`), Tristan Sheedy (`TristanUniCoding`) and Josiah Enns (`Jjmenns`).

Aryan Bhatia ([`AryanBhatia006`](https://github.com/AryanBhatia006)) contributed during Sprints 1 and 2 and was not part of Team 5 during Sprints 3 and 4. His earlier contributions remain credited in their historical context.

- Dhiren: initial ranged projectiles/abstraction, player-system integration, ammunition fix, Mockito combat regressions, latest-main conflict integration and 19 movement/ledge regression tests.
- Darcy: movement/grapple/swing, projectile improvements, weapon-coordinator refactor, melee logic and related tests.
- Rohan: player health/i-frames/death integration, camera/SOLID-layer integration, and the new rope wrapping/persistence/climbing commits.
- Tristan: player sprites, locomotion/death animations, charged bow, damping restoration and submission integration.
- Josiah: hurt/earlier bow animation work, later melee/dash/air-dash assets and animation-anchor integration.

Credits follow verified history rather than assigning every change to the PR submitter. Inventory, HUD, terrain and enemy death integrations include other teams’ work and retain their authorship.

Dhiren Malik (`deerainn`) expanded regression coverage, corrected arrow collision-filter initialisation order, added the grapple contact guard, addressed maintainability findings and corrected Sonar coverage-report generation.

Darcy Franklin (`DarcyMF`) developed charged grappling, trajectory preview, slack-rope behaviour and associated tests. Rohan Shirkhedkar (`Rohanator2314`) contributed arrow alignment, flight-rope tracking, bend preservation, corner climbing and bow-charge animation fixes.

Tristan Sheedy (`TristanUniCoding`) and Josiah Enns (`Jjmenns`) contributed the movement, animation, melee and presentation overhaul. Earlier subsystem authorship and cross-team contributions remain credited in the individual feature pages.
