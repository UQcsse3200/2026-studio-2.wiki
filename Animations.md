<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Player Animation</h1>
<h2>Introduction</h2>
<p>The Player Animation System drives which sprite clip the player renders — idle, walking, sprinting, jumping, taking damage, melee attacking, or drawing/holding/releasing the bow. It doesn't decide <em>when</em> any of these things happen; <code>PlayerAnimationController</code> is a pure listener that reacts to events fired by input, movement and combat components, and translates them into calls on <code>AnimationRenderComponent</code>. This mirrors the movement system's split between input and behaviour: animation never triggers gameplay logic, only visuals.</p>
<h2>Architecture</h2>
<h3>PlayerAnimationController</h3>
<p>Holds a set of boolean state flags (<code>moving</code>, <code>sprinting</code>, <code>jumping</code>, <code>hurt</code>, <code>attacking</code>, <code>drawingBow</code>, <code>holdingBow</code>, <code>releasingBow</code>) and listens for the corresponding gameplay events:</p>
<pre><code class="language-java">entity.getEvents().addListener("walk", this::walk);
entity.getEvents().addListener("walkStop", this::walkStop);
entity.getEvents().addListener("sprint", this::sprint);
entity.getEvents().addListener("sprintStop", this::sprintStop);
entity.getEvents().addListener("jumpStart", this::jumpStart);
entity.getEvents().addListener("hurt", this::hurt);
entity.getEvents().addListener("melee", this::meleeAttack);
entity.getEvents().addListener("attackChargeStart", this::bowDrawStart);
entity.getEvents().addListener("attackAnimation", this::bowRelease);
entity.getEvents().addListener("attackCancelled", this::bowCancel);
</code></pre>
<p>Each handler updates the relevant flags and either starts a new clip directly or calls <code>updateAnimation()</code>, which resolves the current movement state to a clip name:</p>
<pre><code class="language-java">String desired = moving ? (sprinting ? "sprint" : "walk") : "idle";
if (!desired.equals(animator.getCurrentAnimation())) {
  animator.startAnimation(desired);
}
</code></pre>
<h3>Animation Priority</h3>
<p>One-shot states (jumping, hurt, melee, bow draw/release) take priority over the looping movement clips. Movement handlers (<code>walk</code>, <code>walkStop</code>, <code>sprint</code>, <code>sprintStop</code>) only call <code>updateAnimation()</code> when none of <code>jumping</code>, <code>drawingBow</code> or <code>releasingBow</code> are active, so a walk key press mid-jump or mid-bow-draw doesn't cut the animation short. Starting a higher-priority animation (jump, hurt, melee, bow draw) always clears the others and calls <code>restoreScale()</code> first, so overlapping states can't leave stale flags or a stuck scale multiplier behind.</p>
<h3>Bow Draw / Hold / Release Lifecycle</h3>
<p>The bow has three linked clips instead of one, matching the charge-up mechanic in <code>BowComponent</code>:</p>
<ul>
<li><strong><code>attackChargeStart</code></strong> → <code>bowDrawStart()</code> — begins the draw animation and sets <code>drawingBow = true</code>.</li>
<li>Once the draw clip finishes, <code>updateAnimation()</code> notices <code>drawingBow &amp;&amp; !holdingBow &amp;&amp; animator.isFinished()</code> and switches to the looping <code>bowHold</code> clip, so the pose holds steady for as long as the button stays down.</li>
<li><strong><code>attackAnimation</code></strong> (fired by <code>BowComponent</code> when the shot actually fires) → <code>bowRelease(direction)</code> — flips the sprite to face the shot direction, plays the short <code>bowRelease</code> clip, and sets <code>releasingBow = true</code>.</li>
<li><strong><code>attackCancelled</code></strong> (fired when the shot is on cooldown or has no valid direction) → <code>bowCancel()</code> — drops straight back to idle/walk with no release clip, since no arrow was actually fired.</li>
</ul>
<p><code>update()</code> watches for the release clip finishing and only then restores scale and falls back to the movement state:</p>
<pre><code class="language-java">} else if (releasingBow &amp;&amp; animator.isFinished()) {
  releasingBow = false;
  restoreScale();
  updateAnimation();
}
</code></pre>
<h3>Bow Scale Pulse</h3>
<p>Both drawing and releasing the bow scale the whole entity up by <code>BOW_SCALE</code> (1.15×) via <code>applyBowScale()</code>, giving the draw a bit of visual weight. <code>restoreScale()</code> puts it back to <code>baseScale</code>, captured once in <code>create()</code>. Every path that can interrupt a bow animation (<code>jumpStart</code>, <code>hurt</code>, <code>meleeAttack</code>, <code>bowCancel</code>, and the release-finished branch in <code>update()</code>) calls <code>restoreScale()</code>, so the player can't get stuck oversized.</p>
<h2>Events</h2>

Event | Fired by | Handled by
-- | -- | --
walk / walkStop | KeyboardPlayerInputComponent | PlayerAnimationController
sprint / sprintStop | KeyboardPlayerInputComponent | PlayerAnimationController
jumpStart | PlayerActions | PlayerAnimationController
hurt | Combat/damage system | PlayerAnimationController
melee | Melee attack behaviour | PlayerAnimationController
attackChargeStart | ArrowSelectionComponent (on shoot, standard arrow only) | BowComponent, PlayerAnimationController
attackAnimation | BowComponent (on a successful fire) | PlayerAnimationController
attackCancelled | BowComponent (zero direction or on cooldown) | PlayerAnimationController


<h2>Testing</h2>
<p>The animation <em>state machine</em> itself (<code>PlayerAnimationController</code>) has no dedicated automated tests yet — coverage currently sits on the components that fire the events it listens to (e.g. <code>BowComponentTest</code>, <code>ArrowSelectionComponentTest</code>, <code>KeyboardPlayerInputComponentTest</code>). Verify manually by running the desktop game and checking that:</p>
<ul>
<li>Walking/sprinting swap cleanly and don't interrupt a jump or bow draw already in progress</li>
<li>Holding the fire button draws the bow once, then settles into a steady hold pose rather than replaying the draw</li>
<li>Releasing fires the release clip and returns to idle/walk at the correct scale</li>
<li>Cancelling a charge (letting go with no valid aim, or shooting on cooldown) snaps back to idle without playing a release clip</li>
<li>Getting hit, jumping, or meleeing while the bow is drawn correctly resets scale and clears the bow flags</li>
</ul>
<p><code>PlayerAtlasTest</code>, which asserted region counts and dimensions on <code>player.atlas</code>, is currently commented out because the atlas is still being reworked as new sprite sheets (melee, bow) are added.</p>
<h2>Known Limitations</h2>
<ul>
<li>No blending/crossfade between clips — every transition is a hard cut.</li>
<li><code>holdingBow</code> is set inside <code>updateAnimation()</code> but never reset outside of the flag resets in <code>jumpStart</code>/<code>hurt</code>/<code>meleeAttack</code>/<code>bowCancel</code>/the release-finished branch — worth double-checking it can't be left <code>true</code> across a full draw→cancel→draw cycle.</li>
<li>Melee attack has an event listener (<code>melee</code> → <code>meleeAttack()</code>) but no code path yet triggers it from a real melee input/attack component.</li>
<li>The bow scale pulse is entity-wide, so it also scales the collider's <em>visual</em> footprint, not just the sprite — fine for now since the collider itself is unaffected, but worth knowing if hitboxes are ever derived from render scale.</li>
</ul>
<h2>Relevant Development Links</h2>
<p>Advanced Ranged Attack Mechanics and Attack Animations #84</p>
<h2>Contribution Attribution</h2>
<p>Bow draw/hold/release animation states and scale pulse were added as part of the ranged attack rework (PR #84). Original animation controller (idle/walk/sprint/jump/hurt) and sprite atlas by Darcy Franklin (DarcyMF).</p></body></html><!--EndFragment-->
</body>
</html>