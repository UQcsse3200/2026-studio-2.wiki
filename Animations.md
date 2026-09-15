# Player Animation

## Introduction

The Player Animation System selects sprite clips in response to movement, combat and input events. `PlayerAnimationController` drives `AnimationRenderComponent`; combat damage stays in the combat components. Death-animation completion also signals the screen to finish the player-loss transition.

This existing wiki page previously described the separate, unmerged [PR #84](https://github.com/UQcsse3200/2026-studio-2/pull/84) animation design. The current description instead references main `9fa2e67` and open [PR #145](https://github.com/UQcsse3200/2026-studio-2/pull/145) at `594edee`, reviewed **15 September 2026**. Pending features are not presented as merged.

## Architecture

```mermaid
flowchart LR
    Input["Input / ItemUseComponent"] --> Controller["PlayerAnimationController"]
    Actions["PlayerActions"] --> Controller
    Stats["CombatStatsComponent"] --> Controller
    Controller -->|select clip and facing| Renderer["AnimationRenderComponent"]
    Factory["PlayerFactory / atlas"] -->|register clips| Renderer
    Controller -->|deathAnimationFinished| Screen["Game screen"]
```

### `PlayerAnimationController`

Main registers idle, walk and sprint loops; jump, hurt and death one-shots; and a sleep loop. Horizontal movement flips the sprite. The controller resolves ordinary locomotion using:

```java
String desired = moving ? (sprinting ? "sprint" : "walk") : "idle";
```

PR #145 additionally registers `melee`, `dash`, `air_dash`, `bow_draw`, `bow_hold` and `bow_shoot`. Its actual state flags include `moving`, `sprinting`, `jumping`, `dashing`, `hurt`, `attacking`, `dead`, `charging`, `drawingIn` and `bowActive`; the older `drawingBow`/`holdingBow`/`releasingBow` API on this page belongs to a different branch.

### `AnimationRenderComponent` and Sprite Alignment

The older PR #84 design described an entity-wide 1.15× bow scale pulse. That is not the reviewed PR #145 implementation. Instead, the renderer supports per-animation pixel anchors so larger melee/dash/bow canvases align with the player. Left-facing rendering mirrors the horizontal anchor.

Shared pixel scaling and UV-based flipping already exist on main; the per-animation anchor extension is pending. PR #145 also makes `isFinished()` return false for looping playback modes, preventing a hold loop from being mistaken for a completed one-shot. Playback time advances only while the entity service is unpaused.

## Animation Lifecycle

### Animation Priority

Death starts the one-shot death clip and suppresses normal movement/hurt handling. Its completion emits `deathAnimationFinished` once, allowing the main/tutorial screen to schedule removal and display the loss screen.

PR #145 guards a clean active bow sequence against subsequent jump, dash, hurt and melee animation requests. This is animation priority, not damage immunity or an action lock. It is not a complete mutually exclusive state machine: movement handlers lack a hurt guard, beginning a charge does not clear every pre-existing flag, and `sleep()` lacks dead/bow guards. Those source-level limitations remain unresolved.

### Bow Draw / Hold / Release — PR #145

1. `chargeStart` starts one-shot `bow_draw`, records the aimed facing and enters the bow state.
2. Draw completion enters looping `bow_hold`.
3. `chargeRelease` starts one-shot `bow_shoot`, including release before the draw clip finishes.
4. Shoot completion clears the attack/bow state and returns to locomotion.
5. Death overrides the sequence and the bow component cancels its pending projectile.

The current implementation uses **`chargeStart` and `chargeRelease`**, not the former page's `attackChargeStart` and `attackCancelled`. The bow still emits `attackAnimation` on firing, but that event does not drive this current draw/hold/shoot controller path. E fires instantly and should not be described as automatically playing the full charged sequence.

### Events

| Event | Source | Animation response |
| --- | --- | --- |
| `walk` / `walkStop` | Keyboard input | Locomotion state/facing |
| `sprint` / `sprintStop` | Keyboard input | Sprint state |
| `jumpStart` | PlayerActions | Jump clip |
| `hurt` | Accepted combat damage | Hurt clip, subject to priority guards |
| `death` | Health reaches zero | Death clip |
| `deathAnimationFinished` | Animation controller | Screen handles player removal/loss |
| `melee` (PR #145 animation) | Left-click input | Melee clip, independent of whether damage ray hits |
| `dashStart` / `airDashStart` (PR #145) | PlayerActions | Both currently select `air_dash` |
| `chargeStart` / `chargeRelease` (PR #145) | ItemUseComponent | Bow draw/hold/shoot |
| `sprintEnd` (PR #145) | PlayerActions | End sprint animation state after grace period |

## Tuning

Clip timing is registered in `PlayerFactory`. Frame duration is not total clip length; total length also depends on the number of atlas frames.

| Clip | Seconds per frame | Playback | Revision |
| --- | --- | --- | --- |
| idle | 0.2 | Loop | Main |
| walk | 0.1 | Loop | Main |
| sprint | 0.125 | Loop | Main |
| jump | 0.075 | One-shot | Main |
| hurt | 0.04 | One-shot | Main |
| death | 0.1458 | One-shot | Main |
| sleep | 0.1458 | Loop | Main |
| melee | 0.03 | One-shot | PR #145 |
| dash / air_dash | 0.025 | One-shot | PR #145 |
| bow_draw | 0.08 | One-shot | PR #145 |
| bow_hold | 0.1 | Loop | PR #145 |
| bow_shoot | 0.05 | One-shot | PR #145 |

These are presentation values, not damage, attack-cooldown or invulnerability timings.

## Testing

Dedicated animation tests now exist; the old statement that the controller has no tests is obsolete.

- `PlayerAnimationControllerTest`: selected locomotion/death transitions, one-time death completion, and pending draw/hold/shoot, quick release, tested bow priorities and death override.
- `PlayerAtlasTest`: active tests for named atlas regions, including bow additions; not comprehensive melee/dash asset assertions.
- `AnimationRenderComponentTest`: scaling, flipping and looping-completion behaviour.
- `PlayerCombatIntegrationTest`: bow charging and death cancellation in the real inventory/weapon flow with Mockito dependencies, not visual playback.

The recorded 435-test pass applies to executable revision `0c08a7f` before the new grapple commits. No fresh game tests or visual playtest were performed for this wiki revision. Manually check bow quick/long hold, last-arrow release, facing/anchor alignment, hurt/movement overlaps, ground/air dash visuals and death completion. See [Player Attack System](Player-Attack-System#testing) for combat regression evidence.

## Known Limitations

- Both dash event handlers currently play `air_dash`, despite registering a separate `dash` clip.
- Movement can interrupt hurt feedback; pre-existing state flags can alter bow completion order.
- `sleep()` can replace a bow/death clip if triggered.
- Animation completion depends on clip time, not landing detection or i-frame duration.
- Tests verify selected transitions/render calls, not every frame's visual alignment or gameplay overlap.

## Relevant Development Links

- [Player sprite/animation PR #67](https://github.com/UQcsse3200/2026-studio-2/pull/67)
- [Merged animation update PR #134](https://github.com/UQcsse3200/2026-studio-2/pull/134)
- [Historical alternative animation work PR #84](https://github.com/UQcsse3200/2026-studio-2/pull/84)
- [Pending combined mechanics PR #145](https://github.com/UQcsse3200/2026-studio-2/pull/145)
- [Reviewed controller source](https://github.com/UQcsse3200/2026-studio-2/blob/594edee4b70338f7754bb469b87a416310fe02cc/source/core/src/main/com/csse3200/game/components/player/PlayerAnimationController.java)

## Contribution Attribution

Tristan Sheedy (`TristanUniCoding`) developed/refined the base player sprites, movement/death animation integration and newer charged-bow sequence. Josiah Enns (`Jjmenns`) contributed hurt and earlier bow animation work, then melee/dash/air-dash assets and anchor integration. PR #84 remains credited as historical work, not silently presented as PR #145's API.

Darcy Franklin implemented the movement/grapple systems that supply related gameplay behaviour. The earlier blanket attribution of the original player sprite/controller work to Darcy is corrected here to reflect commit authorship. Shared renderer and cross-team contributions retain their repository history.
