---
name: cocos-typescript
description: >
  Cocos Creator 3.8.x component scripting in TypeScript: @ccclass/@property decorators,
  lifecycle order, node and input events, and the type check. Use when writing or debugging
  a component script, a @property field is missing from the Inspector, lifecycle callbacks
  fire in a surprising order, or an event handler keeps firing after a scene change.
  Not for scene and prefab structure (`cocos-nodes-scenes`), UI layout (`cocos-ui`) or
  tweens and clips (`cocos-animation`).
---

# Cocos Creator TypeScript (3.8.x)

Write component scripts the way Creator 3.8 expects: decorator-registered classes,
lifecycle-aware initialization, and events that get unregistered. Targets
**Cocos Creator 3.8.x** (3.8.8 is the current LTS patch; see Version notes). Confirm the
project's pinned version before writing code — Creator 2.x uses the older `cc.Class`
API and is not compatible with anything here.

## When to use

- Writing, refactoring or reviewing a `@ccclass` component script.
- A `@property` field does not appear in the Inspector, or appears with the wrong control.
- `onLoad`/`start`/`update` ordering bugs: a component reads a sibling node before it exists.
- Event handlers that fire twice, or keep firing after their node was destroyed.

**When _not_ to use:** node trees, prefabs and asset loading → `cocos-nodes-scenes`;
Canvas/Widget/Label work → `cocos-ui`; tween and Animation timing → `cocos-animation`;
2D colliders and contacts → `cocos-physics2d`.

## Core workflow

1. **Confirm the version first.** Read the `creator` field in the project's
   `package.json` (or `project.json` in older layouts). Everything in this skill assumes
   3.8.x; say which version the code targets when you hand it over.
2. **Register the class with `@ccclass('UniqueName')`.** The name is how scenes and
   prefabs refer to the script (through its `.meta` UUID), so keep it unique across the
   project and stable once a scene uses it.
3. **Expose editor fields with `@property`.** Pass the type for assets and nodes
   (`@property(Node)`, `@property(Prefab)`, `@property([Node])` for arrays), and use the
   options object for `tooltip`, `range`, `visible` conditions and display names.
4. **Initialize in the right lifecycle phase** (table below): own fields and cached
   `getComponent` results in `onLoad`; anything that reads other nodes in `start`.
5. **Register events in `onEnable`, unregister in `onDisable`** (or pair `onLoad` with
   `onDestroy` for one-shot registrations). Pass the same callback and the same `this`
   target to `off` — a different target silently fails to remove the handler.
6. **Guard async callbacks.** Any callback that can run after the node is gone (load
   callbacks, timers, tween completions) checks `isValid(this.node)` or `this.isValid`
   before touching the node.
7. **Type-check before you finish:** `npx tsc --noEmit -p tsconfig.json` from the
   project root. Creator generates the `cc` module types, so this runs without opening
   the editor and catches decorator and import mistakes the editor would only show on
   preview.

## Lifecycle order

| Callback | When | Fits |
|----------|------|------|
| `onLoad` | node first becomes active, once | own-field init, cache `getComponent` results, register long-lived listeners |
| `onEnable` | component enabled (after `onLoad`, and on every re-enable) | event registration paired with `onDisable` |
| `start` | just before the first `update`, once | init that reads other nodes (all `onLoad` calls in the scene have run) |
| `update(dt)` | every frame | per-frame logic; `dt` is seconds |
| `lateUpdate(dt)` | after every `update` | camera follow and other read-after-move work |
| `onDisable` | component disabled | unregister what `onEnable` registered |
| `onDestroy` | node destroyed | release assets (`decRef`), unregister global listeners, stop tweens |

## Patterns

### 1. A component skeleton with editor fields

```typescript
import { _decorator, Component, Node, Vec3 } from 'cc';
const { ccclass, property } = _decorator;

@ccclass('PlayerController')
export class PlayerController extends Component {
    @property(Node)
    target: Node | null = null;

    @property({ tooltip: 'Move speed, units per second', range: [0, 1000, 10] })
    speed = 120;

    private _dir = new Vec3();          // own scratch vector, reused every frame

    start() {
        // Cross-node reads live here: every onLoad in the scene has already run.
        this._dir.set(1, 0, 0);
    }

    update(dt: number) {
        if (this.speed === 0) return;
        const p = this.node.position;   // engine-owned object: read it, do not store it
        this.node.setPosition(
            p.x + this._dir.x * this.speed * dt,
            p.y + this._dir.y * this.speed * dt,
            p.z,
        );
    }
}
```

### 2. Node events, paired on and off

```typescript
import { _decorator, Component, Node, EventTouch } from 'cc';
const { ccclass } = _decorator;

@ccclass('TapTarget')
export class TapTarget extends Component {
    onEnable() {
        this.node.on(Node.EventType.TOUCH_END, this.onTap, this);
    }

    onDisable() {
        // Same callback, same target: that pair is what makes off() find the handler.
        this.node.off(Node.EventType.TOUCH_END, this.onTap, this);
    }

    private onTap(event: EventTouch) {
        // handle the tap
    }
}
```

Global input follows the same pairing with `input.on(Input.EventType.KEY_DOWN, ...)` /
`input.off(...)`. For a decoupled cross-system bus, a shared `EventTarget` instance works
the same way; the pairing discipline is identical.

### 3. Async callback with a validity guard

```typescript
resources.load('prefabs/enemy', Prefab, (err, prefab) => {
    if (err || !isValid(this.node)) return;   // the spawner may be gone by now
    const enemy = instantiate(prefab);
    this.node.addChild(enemy);
});
```

## Gotchas

- **`node.position` is a borrowed reference.** The getter returns an engine-internal
  `Vec3` that later engine writes reuse. Reading components out of it (as in Pattern 1)
  is fine; storing the object, or mutating it and expecting the node to follow, produces
  positions that change on their own. Keep your own `Vec3` for math.
- **Reading sibling nodes in `onLoad`.** `onLoad` order across nodes follows the scene
  tree, not your mental model; a sibling's fields may not be set yet. Cross-node setup
  belongs in `start`.
- **`off` with a different target removes nothing.** `on` and `off` match on
  (event, callback, target). Registering with `this` and removing without it leaves the
  handler alive, which shows up as double-firing or callbacks on destroyed nodes.
- **Renaming or moving a script file breaks scene links.** Scenes and prefabs bind to a
  script through the UUID in its `.meta` file, not by path. Rename inside the editor so
  the `.meta` travels with the file; see `cocos-nodes-scenes` for the full `.meta` rules.
- **Two classes with the same `@ccclass` name** collide in the class registry; the second
  registration wins and prefabs quietly get the wrong script. Keep names unique.
- **`scheduleOnce` used as an animation timer** drifts away from the clip it imitates
  whenever the art changes. Frame-exact timing belongs to Animation frame events —
  see `cocos-animation`.
- **Decorator fields with initializers that touch the scene.** Field initializers run at
  construction, before the node is in the tree; keep them to plain values.

## Related skills

- `cocos-nodes-scenes` for prefabs, scene loading and where scripts may live.
- `cocos-ui` for the UI components these scripts usually drive.
- `cocos-animation` for tween and Animation work started from a component.
- `game-feel` for the portable juice concepts behind feedback code.

## Version notes

Last verified: 2026-12-06 against Cocos Creator 3.8.8, the current 3.8 LTS patch.

- Baseline is the 3.8.x line: `_decorator` (`@ccclass`, `@property`), the `cc` module,
  and the lifecycle above. Creator 2.x (`cc.Class`, `cc.Node`) is a different API and
  out of scope here.
- COCOS 4 (open-sourced in 2026) evolves from 3.8 with forward compatibility as its
  stated goal; projects still pin 3.8.x unless a migration is planned.

Sources: [Creator 3.8 manual](https://docs.cocos.com/creator/3.8/manual/en/),
[Creator 3.8 API](https://docs.cocos.com/creator/3.8/api/en/), and community practice
adapted from hsiaozzz/cocos-creator-skill (MIT).
