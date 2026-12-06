---
name: cocos-nodes-scenes
description: >
  Cocos Creator 3.8.x structure: node/component composition, prefabs, scene loading and
  transitions, Asset Bundles, resources.load rules and .meta discipline. Use when spawning
  enemies from a prefab, switching scenes, loading assets at runtime, or when references
  break after a file is moved or a .meta file goes missing. Not for component scripting
  itself (`cocos-typescript`), UI layout (`cocos-ui`) or build settings
  (`cocos-build-publish`).
---

# Cocos Creator Nodes & Scenes (3.8.x)

Compose a game from nodes with components, instance prefabs at runtime, and load assets
through the two channels Creator offers (editor references and bundles) without losing
references. Targets **Cocos Creator 3.8.x** (3.8.8 is the current LTS patch; see
Version notes).

## When to use

- Structuring scenes and node trees, or instancing a `Prefab` (enemies, bullets, popups).
- Switching scenes with `director.loadScene`, preloading, or keeping a node alive across
  scenes.
- Loading assets at runtime with `resources.load` or `assetManager` bundles — or
  debugging a load that returns an error.
- References that broke after moving/renaming a file, or a fresh checkout that lost
  textures and scripts.

**When _not_ to use:** writing the component code itself → `cocos-typescript`; Canvas
and Widget layout → `cocos-ui`; what goes into a build and per-platform settings →
`cocos-build-publish`.

## Core workflow

1. **Read the project layout first.** A typical 3.8 project keeps scenes, scripts,
   prefabs, textures and a resources folder under the project's assets directory
   (assets/scenes, assets/scripts, assets/prefabs, assets/textures, assets/resources).
   Follow the project's existing folders instead of inventing a parallel structure.
2. **Model with composition.** Small single-purpose node subtrees saved as prefabs, a
   component script on the root carrying the behaviour, `@property` fields for its
   configuration. Prefer composing prefabs over deep prefab inheritance.
3. **Instance at runtime** with `instantiate(prefab)` → set initial state →
   `parent.addChild(node)`. An instantiated node that is never added to the tree runs
   no lifecycle callbacks.
4. **Choose the loading channel deliberately:**
   - **Editor references** (`@property` fields bound in the Inspector) for assets known
     at edit time — any folder, no path strings.
   - **`resources.load`** for path-driven loads; it only reaches the assets/resources
     folder.
   - **Asset Bundles** for grouped content (a level, a skin pack) that loads and
     releases as a unit, and for mini-game subpackages.
5. **Switch scenes with `director.loadScene`** (preload first for heavy scenes), and
   use `director.addPersistRootNode` sparingly for the few nodes (music, session state)
   that genuinely span scenes.
6. **Release what you loaded.** Runtime-loaded assets are reference-counted: pair loads
   with `decRef()`/`assetManager.releaseAsset`, and release whole bundles with
   `bundle.releaseAll()` when a level ends. Editor-referenced assets are managed by
   the scene that references them.
7. **Keep `.meta` files with their assets.** Every asset has a same-named `.meta`
   carrying its UUID; the editor generates it. New files get their `.meta` by being
   imported through the editor (or a project refresh), and `.meta` files are committed
   alongside the assets.

## Patterns

### 1. Instance a prefab and configure it before it enters the tree

```typescript
import { _decorator, Component, Prefab, instantiate, Vec3, isValid } from 'cc';
const { ccclass, property } = _decorator;

@ccclass('EnemySpawner')
export class EnemySpawner extends Component {
    @property(Prefab)
    enemyPrefab: Prefab | null = null;

    spawn(at: Vec3) {
        if (!this.enemyPrefab || !isValid(this.node)) return;
        const enemy = instantiate(this.enemyPrefab);
        enemy.setPosition(at);            // state first...
        this.node.addChild(enemy);        // ...then addChild runs its onLoad/start
    }
}
```

### 2. Load from `resources` (path without extension, type given)

```typescript
resources.load('prefabs/enemy', Prefab, (err, prefab) => {
    if (err || !isValid(this.node)) return;
    const node = instantiate(prefab);
    this.node.addChild(node);
});
```

The path is relative to the assets/resources folder and carries no file extension. Assets
outside that folder are reached through `@property` references or bundles, not by
extending the path.

### 3. Load and release an Asset Bundle

```typescript
assetManager.loadBundle('levels', (err, bundle) => {
    if (err || !bundle) return;
    bundle.load('level-2', Prefab, (loadErr, prefab) => {
        if (loadErr || !isValid(this.node)) return;
        this.node.addChild(instantiate(prefab));
    });
});

// When the level is done:
assetManager.getBundle('levels')?.releaseAll();
assetManager.removeBundle(assetManager.getBundle('levels')!);
```

### 4. Scene switch with preload and a completion callback

```typescript
director.preloadScene('Game', (err) => {
    if (err) return;
    director.loadScene('Game', (loadErr) => {
        if (loadErr) console.error(loadErr);
    });
});
```

## Gotchas

- **A missing `.meta` loses the asset's identity.** References in scenes and prefabs
  store UUIDs from `.meta` files. A checkout or copy that drops them makes the editor
  mint new UUIDs, and every stored reference quietly points nowhere. Commit `.meta`
  files; after moving files outside the editor, reopen the project and check the
  affected scenes before building.
- **Renaming a script in the file system breaks its scenes.** The script-to-UUID
  binding lives in the script's `.meta`; rename or move scripts inside the editor so
  the pair travels together.
- **`resources.load` with an extension fails.** `'prefabs/enemy.prefab'` finds nothing;
  the API wants `'prefabs/enemy'` plus the asset type.
- **`instantiate` without `addChild` is inert.** The clone exists but is outside the
  scene tree: no rendering, no lifecycle, no events.
- **Frequent instantiate/destroy churns the GC.** Bullets, coins and other short-lived
  nodes belong in a `NodePool` (or a small hand-rolled pool): `pool.get()` on spawn,
  stop its tweens, `pool.put(node)` on despawn.
- **Persist-root nodes accumulate.** `addPersistRootNode` nodes survive every scene
  switch, including their children and listeners; keep the set tiny and remove them
  with `removePersistRootNode` when their job ends.
- **Two rapid `loadScene` calls race.** The second call supersedes the first; guard
  transitions with a flag, and check `isValid` inside load callbacks that touch nodes
  from the outgoing scene.
- **Bundle names are load parameters.** A bundle configured as a subpackage in the
  build panel is loaded by the folder/bundle name set there; a mismatch surfaces as a
  load error only at runtime, so keep the names in one constants file.

## Related skills

- `cocos-typescript` for the component code that drives these nodes.
- `cocos-ui` for Canvas trees and panel management.
- `cocos-build-publish` for how scenes and bundles are selected into a build.
- `save-systems` for persisting game state across runs (a different concern from
  scene structure).

## Version notes

Last verified: 2026-12-06 against Cocos Creator 3.8.8, the current 3.8 LTS patch.

- `resources`, `assetManager` bundles and the `.meta`/UUID model are 3.8.x behaviour;
  Creator 2.x asset APIs differ and are out of scope.
- HarmonyOS Next targets exist from 3.8.5; bundle/subpackage behaviour for mini-game
  channels is covered in `cocos-build-publish`.

Sources: [Creator 3.8 manual](https://docs.cocos.com/creator/3.8/manual/en/),
[Creator 3.8 API](https://docs.cocos.com/creator/3.8/api/en/), and community practice
adapted from hsiaozzz/cocos-creator-skill (MIT).
