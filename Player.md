# Player — Team 5

## Introduction

Team 5 develops the player’s movement, grapple, combat, health and sprite-animation systems. This overview connects the wiki’s existing player pages; it does not replace their detailed documentation.

### Reviewed Implementation Status

Reviewed **15 September 2026** against main [`4941dba`](https://github.com/UQcsse3200/2026-studio-2/commit/4941dba0d34ee05956853892d6db4384d39e6d35), which merged [PR #145](https://github.com/UQcsse3200/2026-studio-2/pull/145). The player mechanics described below are merged unless explicitly labelled as branch-specific.

| Area | Merged implementation |
| --- | --- |
| Movement | Walk, sprint, ground jump, air control, dash/recovery and S ledge dropping |
| Grapple | Projectile attachment, swing, saved-damping restoration, persistent terrain bends and W/S climbing/descent |
| Combat | Inventory-selected arrows, weapon abstraction, melee, projectile damage, charged bow and ammunition rejection fixes |
| Health | Damage/i-frames, HUD events, death/loss integration and level checkpoint-respawn support |
| Animations | Locomotion/death clips, melee/dash/bow sequence, sprite anchors and looping-completion correction |
| Tests | Input, combat, health, animation, grapple geometry/climbing, and movement/ledge regressions |

## Controls

| Input | Action |
| --- | --- |
| A/D or Left/Right | Horizontal movement; pump swing while attached |
| Shift | Sprint; also attempts dash on press |
| Space | Ground jump or boosted grapple release |
| W/S | Climb/descend while attached; S also requests ledge drop |
| Left click | Aimed melee |
| E | Use selected item once per press; immediate combat-arrow shot |
| Right click | Combat arrows charge on press and fire on release |
| Hold/release right click with rope arrow | Keep grapple active / detach |
| 1–9, comma/period | Select slot, previous/next item |
| F / B / R / Forward Delete | Interact, backpack, drop selected stack, delete selected stack |

Number keys select slots rather than fixed arrow types. Q cycling is obsolete. S dispatches both grapple-descent and ledge-drop requests; it is not an exclusive context switch.

The [Arrow Selection Wheel](Arrow-Selection-Wheel) is documented separately: PR #101 merged into the inventory branch, while [PR #144](https://github.com/UQcsse3200/2026-studio-2/pull/144) remains open at this snapshot. Its Tab binding is not a current-main player control.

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

`PlayerFactory` assembles the player entity, including one animation controller and the level team's `RespawnComponent`. Input emits requests; movement, combat and grapple components apply behaviour; health and animation events connect gameplay to presentation. Each subsystem page explains its own component responsibilities.

### Subsystem Documentation

- [Player Movement](Player-Movement): walking, sprint, jumping and dash.
- [Player Grappling](Player-Grappling): attachment, swinging and wrapping/climbing.
- [Player Attack System](Player-Attack-System): bow, melee, ammunition, weapon abstraction and combat regression testing.
- [Animations](Animations): player sprite/controller states, including the charged bow.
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

Input, movement/grapple, weapons, projectiles, health and animation have component tests. The [attack page](Player-Attack-System#testing) records combat integration coverage; [Player Movement](Player-Movement#testing) describes the new Mockito-backed tests, and the [HUD test plan](Player-HUD-Test-Plan) covers visual checks.

Recorded Java 21 verification at `c900c8d`: **503 tests, zero failures/errors/skips**, with successful `formatCheck` and `javadoc` checks. This includes the grapple wrapping/climbing tests and 19 new movement/ledge tests. The count belongs to that tested submission revision, not to every later main revision; merged main `4941dba` also contains cutscene changes absent from that run. Javadoc has existing documentation warnings.

## Known Limitations

Reviewer playtests reported a walking-animation issue after dashing, a grapple remaining attached after checkpoint respawn, and ignored grapple-side restrictions. These are reviewer-reported findings, not independently reproduced during this documentation update. See [Animations](Animations#known-limitations) and [Player Grappling](Player-Grappling#known-limitations) for evidence and reproduction details. Automated checks do not establish every visual/gameplay combination.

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
| [#84](https://github.com/UQcsse3200/2026-studio-2/pull/84) | Earlier alternative ranged/animation branch | Open; not the reference implementation here |

The original ranged PR [#46](https://github.com/UQcsse3200/2026-studio-2/pull/46) was superseded by #57. [Player Features #7](https://github.com/UQcsse3200/2026-studio-2/issues/7) and subsystem issues track plans; source and merged PRs establish implementation status.

## Contribution Attribution

The team comprises Dhiren Malik (`deerainn`), Darcy Franklin (`DarcyMF`), Rohan Shirkhedkar (`Rohanator2314`), Tristan Sheedy (`TristanUniCoding`), Josiah Enns (`Jjmenns`) and Aryan Bhatia ([`AryanBhatia006`](https://github.com/AryanBhatia006)).

- Dhiren: initial ranged projectiles/abstraction, player-system integration, ammunition fix, Mockito combat regressions, latest-main conflict integration and 19 movement/ledge regression tests.
- Darcy: movement/grapple/swing, projectile improvements, weapon-coordinator refactor, melee logic and related tests.
- Rohan: player health/i-frames/death integration, camera/SOLID-layer integration, and the new rope wrapping/persistence/climbing commits.
- Tristan: player sprites, locomotion/death animations, charged bow, damping restoration and submission integration.
- Josiah: hurt/earlier bow animation work, later melee/dash/air-dash assets and animation-anchor integration.

Dash mechanics commits record `abhatia1be24-bit` as author. Aryan’s confirmed account is `AryanBhatia006`; those handles are not assumed equivalent. Credits follow verified history rather than assigning every change to the PR submitter. Inventory, HUD, terrain and enemy death integrations include other teams’ work and retain their authorship.
