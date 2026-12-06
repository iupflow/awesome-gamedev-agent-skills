---
name: cocos-ui
description: >
  Cocos Creator 3.8.x UI: Canvas and design resolution, fit policy, Widget and Layout,
  SafeArea, Label/Sprite/Button, panel stacks and event-driven HUDs. Use when building a
  HUD or menu, when UI clips or stretches on a different aspect ratio, or when a popup
  stack lets clicks through to the game. Not for the art-direction standard itself
  (`game-art-direction`), panel motion (`cocos-animation`) or scripting basics
  (`cocos-typescript`).
---

# Cocos Creator UI (3.8.x)

Build HUDs and menus that hold their layout across phone, tablet and desktop aspect
ratios, on top of one Canvas policy for the whole project. Targets **Cocos Creator
3.8.x** (3.8.8 is the current LTS patch; see Version notes). The engine-neutral rules —
anchors, one scaling policy, safe areas, screen stacks, event-driven HUDs — live in
`game-ui-ux`; the visual standard they should look like lives in `game-art-direction`.
This skill is the Cocos binding for both.

## When to use

- Building a HUD, menu, inventory/shop screen, or popup flow.
- UI that clips, stretches or drifts when the aspect ratio changes (notches, foldables,
  desktop windows).
- A popup that lets touches reach the game behind it, or a HUD updated by polling every
  frame.

**When _not_ to use:** deciding the visual direction, palette or feedback tiers →
`game-art-direction` (standard) and `game-feel` (juice tiers); panel open/close motion
and button tweens → `cocos-animation`; loading the assets a screen shows →
`cocos-nodes-scenes`.

## Core workflow

1. **Set one design resolution on the Canvas and one fit policy for the project.**
   Portrait games commonly design at 750×1334 with Fit Width (width locked, height
   expands); landscape at 1280×720 or 1920×1080 with Fit Height. The choice is recorded
   once — in the project/template config — and every scene follows it.
2. **Lay out with anchors + `Widget` + `Layout`.** Anchor points place a node relative
   to its parent; `Widget` pins edges with margins; `Layout` arranges rows, columns and
   grids. Hand-placed coordinates are for inside a container, not for screen edges.
3. **Keep critical UI inside the safe area.** Add a `SafeArea` component (or Widget
   margins that clear the notch) to the containers holding health, timers and buttons;
   decorative art may bleed to the edges. Re-check after orientation changes.
4. **Model screens as a stack.** One panel manager owns open/close: opening pushes a
   panel and blocks input below it (a full-screen translucent `BlockInputEvents` or the
   manager's own input gate), closing pops and returns input to the panel beneath.
   Only the top panel takes input.
5. **Drive the HUD from events.** State changes go out through an event hub (a shared
   `EventTarget` or the owning system's callbacks); HUD components subscribe, and on
   open they pull the current value once, because events do not replay history.
6. **Mind the batching while you arrange.** Sprites and Labels interleave draw calls
   when they alternate in the tree. Group by layer (background Canvas or node group,
   content, popups), keep same-atlas sprites adjacent, and prefer a merged background
   image over many small sprites.
7. **Verify on three shapes:** the design resolution, a tall phone ratio (e.g.
   1080×2340) and a wide/short one (e.g. 2560×1080). Screenshot each and look for
   clipped, overlapped or off-safe-area elements before calling the screen done.

## Patterns

### 1. Edge pinning with Widget (code form)

```typescript
import { _decorator, Component, Widget } from 'cc';
const { ccclass } = _decorator;

@ccclass('TopBar')
export class TopBar extends Component {
    onLoad() {
        // Pin to the top edge, stretched across the width, 16 units of margin.
        const w = this.node.getComponent(Widget)!;
        w.isAlignTop = true;  w.top = 16;
        w.isAlignLeft = true; w.left = 16;
        w.isAlignRight = true; w.right = 16;
        w.updateAlignment();
    }
}
```

The same settings are usually authored in the Inspector; code form is for generated
or pooled panels.

### 2. Event-driven HUD value

```typescript
import { _decorator, Component, Label } from 'cc';
const { ccclass, property } = _decorator;

// GameEvents is a shared EventTarget owned by the game state module.
@ccclass('ScoreHud')
export class ScoreHud extends Component {
    @property(Label)
    scoreLabel: Label | null = null;

    onEnable() {
        GameEvents.on('score-changed', this.onScore, this);
        this.render(GameState.score);          // initial pull: events do not replay
    }

    onDisable() {
        GameEvents.off('score-changed', this.onScore, this);
    }

    private onScore(value: number) { this.render(value); }
    private render(value: number) {
        if (this.scoreLabel) this.scoreLabel.string = `${value}`;
    }
}
```

### 3. Label settings that batch and stay legible

- Dynamic text uses a bundled font or the system font; keep a small set of font sizes
  per screen so labels can share a character atlas.
- Set `CacheMode` to `CHAR` for frequently changing labels (scores, timers) so glyphs
  are cached instead of re-rendered into fresh textures.
- Use `Overflow.SHRINK` on fixed boxes that must never spill, and bitmap fonts only for
  high-frequency small numbers (damage pops, combo counters).

## Gotchas

- **Two Canvases with different fit policies** make layers drift apart on resize.
  One Canvas policy per project; extra Canvases (for layer batching) copy it exactly.
- **`Mask` components break batching** and add stencil work. A sliced sprite or a
  pre-clipped image usually covers the same visual need at one draw call.
- **Label/Sprite alternation in the tree** (sprite, label, sprite, label) interleaves
  draw calls and defeats atlases. Reorder so same-material nodes sit together, or
  split layers across sibling groups.
- **Widget alignment runs once at load by default.** After changing a parent's size at
  runtime, call `updateAlignment()` (or set the Widget to always align) so children
  follow.
- **A popup without an input gate** lets `TOUCH_END` reach buttons in the game layer;
  the stack manager's blocker is part of opening a modal, not an optional extra.
- **Buttons need a pressed state that reads at a glance.** Use the Button component's
  transition (scale or color) plus the shared press tween from `cocos-animation`;
  a button that only changes on release feels unresponsive.
- **Safe area is not the same as the design resolution edge.** On notched devices the
  visible edge and the safe edge differ; test with the simulator's safe-area presets,
  not only with clean rectangles.

## Related skills

- `game-art-direction` for the engine-neutral visual standard (design language,
  feedback tiers, asset QA) this UI should implement.
- `game-ui-ux` for the portable layout rules behind the workflow above.
- `cocos-animation` for panel and button motion.
- `cocos-typescript` for the event pairing discipline used in Pattern 2.
- `performance-optimization` when draw calls stay high after layering.

## Version notes

Last verified: 2026-12-06 against Cocos Creator 3.8.8, the current 3.8 LTS patch.

- `Canvas`, `Widget`, `Layout`, `SafeArea`, `Label.CacheMode` and the design-resolution
  fit policies are 3.8.x behaviour. Creator 2.x UI (`cc.Canvas`, adapter managers)
  differs and is out of scope.

Sources: [Creator 3.8 manual](https://docs.cocos.com/creator/3.8/manual/en/),
[Creator 3.8 API](https://docs.cocos.com/creator/3.8/api/en/), and community practice
adapted from hsiaozzz/cocos-creator-skill (MIT).
