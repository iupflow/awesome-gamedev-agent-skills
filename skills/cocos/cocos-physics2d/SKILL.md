---
name: cocos-physics2d
description: >
  Cocos Creator 3.8.x Physics2D: system setup, RigidBody2D types, colliders, collision
  groups and the matrix, contact callbacks and raycasts. Use when a body falls through
  the floor, a contact callback never fires, two objects collide that should pass
  through each other, or a fast body tunnels. Not for 3D physics, feel numbers
  (`physics-tuning`) or scripting basics (`cocos-typescript`).
---

# Cocos Creator Physics2D (3.8.x)

Set up the Box2D-backed 2D physics once, give every body the right type, and let groups
and contact callbacks carry the gameplay rules. Targets **Cocos Creator 3.8.x** (3.8.8
is the current LTS patch; see Version notes). The portable stability concepts —
fixed timestep reasoning, tunnelling, damping — live in `physics-tuning`; this skill
is the Cocos binding.

## When to use

- Enabling 2D physics, adding `RigidBody2D`/`Collider2D` components, or shaping a
  collision matrix.
- A contact or trigger callback that never fires, or fires for the wrong pairs.
- Bodies that tunnel, jitter on slopes, or sleep when they should stay live.
- Ground checks, one-way platforms, sensors and 2D raycasts.

**When _not_ to use:** 3D physics (`PhysicsSystem`/`Collider`) — different system,
different components; movement design and jump feel → the genre skill (e.g.
`platformer`) plus `physics-tuning` for stability numbers; general component code →
`cocos-typescript`.

## Core workflow

1. **Enable the system once, early.** A bootstrap component (or the first scene's
   setup) turns on `PhysicsSystem2D.instance.enable`, sets `gravity` (a `Vec2`,
   default `(0, -320)` in world units) and `allowSleep` for the project. Everything
   else assumes this ran.
2. **Pick the body type per role:**
   - `Static` — ground, walls; no `RigidBody2D` motion at all.
   - `Dynamic` — fully simulated: player, crates, debris.
   - `Kinematic` — moved by code through velocity, pushes dynamics, ignores forces.
   - `AnimatedKinematic` — moved by code through position/animation, still reports
     contacts correctly while teleporting along a path (moving platforms).
3. **Shape colliders to the art, loosely.** `BoxCollider2D`, `CircleCollider2D` or a
   simplified `PolygonCollider2D`; a forgiving shape slightly smaller than the sprite
   reads better than a pixel-exact one. Set `density`, `friction` and `restitution`
   on the collider; set `sensor` for trigger volumes that report contacts without
   blocking.
4. **Route pairs through groups.** Groups are defined in Project Settings → Physics
   (the collision matrix). A collider's `group` property picks its row; the matrix
   decides which pairs collide. Gameplay filtering belongs here, not in callback
   if-chains.
5. **Listen for contacts on the collider**, registered in `onEnable` and removed in
   `onDisable`, using `Contact2DType` events. Callbacks receive
   `(selfCollider, otherCollider, contact)`; read the other body's group or component
   to decide the response.
6. **Move bodies through physics, not transforms.** Dynamic and kinematic bodies
   move via `linearVelocity` (and `applyForce`/`applyLinearImpulse` for dynamics).
   Writing `setPosition` on a simulated body teleports it past the solver and is the
   usual source of tunnelling and missed contacts.
7. **Verify with the debug draw.** Turn on `PhysicsSystem2D.instance.debugDrawFlags`
   (shapes, joints) in a debug build and watch the colliders against the art; most
   "physics is broken" reports are shape or group mismatches that the draw shows at
   a glance.

## Patterns

### 1. Bootstrap the system

```typescript
import { _decorator, Component, PhysicsSystem2D, Vec2 } from 'cc';
const { ccclass } = _decorator;

@ccclass('PhysicsBootstrap')
export class PhysicsBootstrap extends Component {
    onLoad() {
        const sys = PhysicsSystem2D.instance;
        sys.enable = true;
        sys.gravity = new Vec2(0, -640);   // this game's weight; tune per project
        sys.allowSleep = true;             // resting bodies stop costing steps
        // Fixed step: the system accumulates frame time and steps at this rate.
        sys.fixedTimeStep = 1 / 60;
    }
}
```

Solver quality knobs (`velocityIterations`, `positionIterations`) also live on the
instance; raise them when stacks jitter, and measure the cost on a low-end device.

### 2. Contact callback for a ground sensor

```typescript
import { _decorator, Component, Collider2D, Contact2DType, IPhysics2DContact } from 'cc';
const { ccclass } = _decorator;

@ccclass('GroundSensor')
export class GroundSensor extends Component {
    grounded = false;

    onEnable() {
        const col = this.getComponent(Collider2D)!;
        col.on(Contact2DType.BEGIN_CONTACT, this.onBegin, this);
        col.on(Contact2DType.END_CONTACT, this.onEnd, this);
    }

    onDisable() {
        const col = this.getComponent(Collider2D)!;
        col.off(Contact2DType.BEGIN_CONTACT, this.onBegin, this);
        col.off(Contact2DType.END_CONTACT, this.onEnd, this);
    }

    private onBegin(self: Collider2D, other: Collider2D, contact: IPhysics2DContact | null) {
        if (other.group === GROUND_GROUP) this.grounded = true;
    }

    private onEnd(self: Collider2D, other: Collider2D, contact: IPhysics2DContact | null) {
        if (other.group === GROUND_GROUP) this.grounded = false;
    }
}
```

`GROUND_GROUP` is the bit value of the project's ground group (1, 2, 4, 8, … as
defined in the physics settings). A counter of active contacts is sturdier than a
boolean when a sensor can touch two ground colliders at once.

### 3. Raycast for a ground or line-of-sight check

```typescript
const hits = PhysicsSystem2D.instance.raycast(
    fromWorld, toWorld, ERaycast2DType.Closest, GROUND_MASK,
);
const grounded = hits.length > 0;
```

The mask filters by group bits, so the check ignores everything except the groups
it names.

## Gotchas

- **Contacts need a body on at least one side, and both sides awake.** Two bare
  colliders without a `RigidBody2D` in their ancestry do not generate contacts; a
  sleeping body stops reporting until something wakes it (`RigidBody2D.wakeUp()`).
- **The matrix, not the group number, decides collisions.** Setting two colliders to
  different groups changes nothing until the collision matrix row allows or denies
  the pair. Check Project Settings → Physics when a pair misbehaves.
- **`setPosition` on a dynamic body fights the solver.** Teleports skip the swept
  path, so contacts along the way never fire and resting stacks explode. Velocity
  for motion; reserve direct position writes for respawn, followed by
  `body.syncPosition(true)` style resync where the API offers it — or disable and
  re-enable the body around a deliberate teleport.
- **Fast, thin bodies tunnel.** A bullet-speed body against a thin wall needs a
  thicker wall collider, a raycast along its step (Pattern 3), or a smaller
  `fixedTimeStep`; `physics-tuning` covers the trade-offs.
- **Polygon colliders that self-intersect** produce unstable contacts. Keep
  polygons convex where possible, or split a concave outline into a few convex
  colliders on the same body.
- **Callback during a callback.** Creating or destroying bodies inside a contact
  callback runs while Box2D is mid-step; collect the intent and apply it after the
  step (next frame or a deferred queue) instead.
- **Scale on physics nodes distorts shapes.** Non-uniform parent scale stretches
  collider geometry in ways the editor preview understates; keep physics nodes at
  unit scale and size the collider itself.

## Related skills

- `physics-tuning` for the portable stability and feel concepts.
- `cocos-typescript` for the event pairing used in Pattern 2.
- `cocos-nodes-scenes` for spawning the bodies.
- `platformer` (genre) for jump/ground-check design that sits on these primitives.

## Version notes

Last verified: 2026-12-06 against Cocos Creator 3.8.8, the current 3.8 LTS patch.

- `PhysicsSystem2D`, `RigidBody2D`, `Collider2D` and `Contact2DType` are the 3.8.x
  Physics2D surface (Box2D-backed). Creator 2.x physics APIs differ and are out of
  scope.

Sources: [Creator 3.8 manual](https://docs.cocos.com/creator/3.8/manual/en/),
[Creator 3.8 API](https://docs.cocos.com/creator/3.8/api/en/), and community practice
adapted from hsiaozzz/cocos-creator-skill (MIT).
