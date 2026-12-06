---
name: cocos-animation
description: >
  Cocos Creator 3.8.x motion: tween chaining and easing, Animation clips and frame
  events, Spine sharing, and the cleanup that keeps callbacks off destroyed nodes. Use
  when a popup or coin flight feels mechanical, a tween errors after its node is
  destroyed, a hit should land on an exact animation frame, or Spine instances eat
  memory. Not for choosing juice tiers (`game-feel`), the visual standard
  (`game-art-direction`) or UI layout (`cocos-ui`).
---

# Cocos Creator Animation & Tweens (3.8.x)

Motion is where a Cocos game shows its craft: eased tweens for UI and one-off moves,
Animation clips for authored motion, frame events for timing. Targets **Cocos Creator
3.8.x** (3.8.8 is the current LTS patch; see Version notes). The portable concepts —
feedback tiers, trauma shake, hit-stop — live in `game-feel`; the house visual standard
lives in `game-art-direction`. This skill is the Cocos binding for both.

## When to use

- Adding or tuning a tween (popup pop-in, coin flight, button press, reward motion).
- A tween or Animation callback errors, or fires on a node that no longer exists.
- Gameplay timing tied to an animation (hit frame, footstep, spawn moment).
- Spine characters instanced many times, or skeletal motion that costs too much on
  mobile.

**When _not_ to use:** deciding how much feedback an event deserves → `game-feel`;
asset production and visual targets → `create-game-assets` / `game-art-direction`;
where panels sit on screen → `cocos-ui`.

## Core workflow

1. **Pick one owner per motion.** Authored, looping or state-driven motion belongs to
   an `Animation` clip. Short code-driven moves (UI pops, flights, fades) belong to
   `tween`. A property driven by both at once shows whichever wrote last.
2. **Give every tween an easing and a named duration.** Durations and easings live in
   one constants block per project (e.g. `POPUP_DURATION = 0.25`,
   `POPUP_EASING = 'backOut'`), so the whole game shares one motion character and
   tuning happens in one place. The default linear easing is for motion that is
   genuinely constant-speed (conveyors, rotating displays).
3. **Chain sequences with `.to().to().call()`** rather than parallel `scheduleOnce`
   timers; a chain is one object to stop, retime and reason about.
4. **Stop tweens before their target goes away.** Node destroy, scene change and pool
   return each call `Tween.stopAllByTarget(node)`. The full cleanup set lives in
   Pattern 2.
5. **Tie gameplay timing to the clip, not to a copied number.** Hit frames and similar
   moments are Animation frame events (or the `FINISHED` event) authored inside the
   clip, so retiming the art retimes the logic with it.
6. **Share Spine data across instances** (Pattern 3) and keep per-character bone
   counts modest on mobile.
7. **Verify by eye at two frame rates.** Preview at full rate and on a throttled or
   low-end device profile: tween durations are in seconds and hold across frame rates,
   so any difference in feel points at frame events or update-driven motion instead.

## Easing quick table

| Need | Easing | Reads as |
|------|--------|----------|
| Popup / element entrance | `backOut` | overshoot and settle — the default pop |
| Settle into place, panel slide | `quartOut` | fast start, soft landing |
| Jelly emphasis, reward bounce | `elasticOut` | playful wobble; use sparingly |
| Button press return | `backOut` (short) | tactile snap back to 1.0 |
| Anticipation (wind-up) | `quadIn` / `sineIn` | slow start before a release |
| Looping ambient motion | `sineInOut` | breathing, bobbing |

## Patterns

### 1. Popup pop-in as a chain, with the previous run stopped

```typescript
import { _decorator, Component, tween, Tween, Vec3 } from 'cc';
const { ccclass } = _decorator;

const POPUP = { DURATION: 0.25, EASING: 'backOut' } as const;

@ccclass('PopupPanel')
export class PopupPanel extends Component {
    show() {
        Tween.stopAllByTarget(this.node);       // a re-show restarts cleanly
        tween(this.node)
            .set({ scale: new Vec3(0.6, 0.6, 1) })
            .to(POPUP.DURATION, { scale: new Vec3(1, 1, 1) }, { easing: POPUP.EASING })
            .call(() => {
                if (!this.isValid) return;      // guard: the panel may be gone
                this.onShowComplete();
            })
            .start();
    }

    private onShowComplete() { /* enable input, start content timers */ }
}
```

### 2. The cleanup set (onDestroy / pool return)

```typescript
onDestroy() {
    Tween.stopAllByTarget(this.node);                    // all tweens on this node
    this._anim?.off(Animation.EventType.FINISHED, this.onAnimFinished, this);
    this.unscheduleAllCallbacks();                       // schedule / scheduleOnce
    this._skeletonData?.decRef();                       // shared Spine data, Pattern 3
    this._skeletonData = null;
}
```

Pool return (`unuse` in a `NodePool` subclass, or the pool owner's release hook) runs
the same set, plus `this._anim?.stop()`.

### 3. Spine: one shared SkeletonData for every instance

```typescript
@ccclass('EnemySpawner')
export class EnemySpawner extends Component {
    @property(sp.SkeletonData)
    enemySkeletonData: sp.SkeletonData = null!;   // bound once, shared by all enemies

    onLoad() { this.enemySkeletonData.addRef(); } // hold it for this spawner's lifetime

    spawnEnemy(at: Vec3) {
        const enemy = instantiate(this.enemyPrefab);
        enemy.getComponent(sp.Skeleton)!.skeletonData = this.enemySkeletonData;
        enemy.setPosition(at);
        this.node.addChild(enemy);
    }

    onDestroy() { this.enemySkeletonData?.decRef(); }
}
```

Loading the same `SkeletonData` per instance multiplies texture and skeleton memory
by the instance count. Costume changes swap attachments on the shared skeleton
(`setAttachment(slot, attachment)`), which adds no draw call, instead of stacking a
second Skeleton component per layer. On mobile, keeping a character near or under
roughly 60 bones keeps skeletal updates cheap; check the count in the Profiler's
Renderer view when a character feels heavy.

### 4. Squash and stretch that returns to rest

```typescript
// Land: squash to (1.25, 0.75), spring back to exactly (1, 1) with overshoot.
Tween.stopAllByTarget(this.node);
tween(this.node)
    .set({ scale: new Vec3(1.25, 0.75, 1) })
    .to(0.18, { scale: new Vec3(1, 1, 1) }, { easing: 'backOut' })
    .start();
```

Area stays roughly constant (one axis up, the other down), and the final value is the
exact rest scale, so repeated pops never accumulate drift.

## Gotchas

- **Tween callbacks outlive their node.** The tween system is a global registry; it
  keeps ticking a destroyed node's tween and runs its `.call()` against released
  references. This is the most common animation crash in Creator projects, and
  Pattern 2 is the standing answer.
- **`scheduleOnce` duplicating a clip's duration** breaks the moment the clip is
  retimed: the number in code stays, the frame moves. Frame events travel with the
  clip; use `FINISHED` for end-of-clip logic and unregister it in `onDestroy`.
- **A second tween on the same property fights the first.** Two scale tweens on one
  node interleave writes and the node settles at neither target. Stop by target (or
  keep and stop the stored tween reference) before starting the new one.
- **`crossFade` for state changes, `play` for restarts.** `play` restarts a clip from
  frame zero, which pops; `Animation.crossFade(name, duration)` blends, which is what
  locomotion state changes usually want.
- **Frame-rate-dependent motion hides in `update`.** Anything moved by
  `speed * dt` is fine; anything moved by a fixed per-frame increment doubles speed at
  120 Hz. Tweens already step by time — one more reason to prefer them for UI motion.
- **Spine draw calls multiply quietly.** Each Skeleton component is at least one draw
  call, and stacked components for costumes multiply both calls and bone updates;
  attachment swaps on one skeleton avoid both. Same-atlas neighbours batch — verify
  in the Profiler rather than assuming.
- **Particles pooled like nodes.** A `ParticleSystem2D` effect node returned to a
  pool gets an explicit `stopSystem()` (and `resetSystem()` on reuse), or the next
  checkout starts mid-burst.

## Related skills

- `game-art-direction` for the engine-neutral visual standard (feedback tiers,
  motion character, screenshot review loop) this motion should implement.
- `game-feel` for juice tiers, trauma shake and hit-stop design.
- `cocos-ui` for where the animated panels live.
- `cocos-typescript` for the lifecycle and event-pairing rules behind Pattern 2.

## Version notes

Last verified: 2026-12-06 against Cocos Creator 3.8.8, the current 3.8 LTS patch.

- `tween`/`Tween`, `Animation` frame events and `sp.Skeleton` behaviour above are
  3.8.x. Creator 2.x tween and action APIs differ and are out of scope.

Sources: [Creator 3.8 manual](https://docs.cocos.com/creator/3.8/manual/en/),
[Creator 3.8 API](https://docs.cocos.com/creator/3.8/api/en/), and community practice
adapted from Wade-DevCode/awesome-coding-skills-cn `cocos-creator-tween-anim` (MIT)
and hsiaozzz/cocos-creator-skill (MIT).
