# Nekuna fork additions

What this fork adds on top of gamedev-skills/awesome-gamedev-agent-skills
(Apache-2.0), and how it was verified. Added 2026-12-06.

## Added: Cocos Creator engine group — `skills/cocos/`

Six new skills, each a `SKILL.md` in the pack's house format (frontmatter with
"Not for" pointers, When to use, workflow, patterns with code, Gotchas, Related
skills, Version notes), baseline **Cocos Creator 3.8.x** (3.8.8 noted as the
current LTS patch):

| Skill | One line |
|-------|----------|
| `cocos-typescript` | Component scripting: `@ccclass`/`@property` decorators, lifecycle order, node/input event pairing, `tsc --noEmit` verification, reference-semantics pitfalls. |
| `cocos-nodes-scenes` | Node/component composition, prefabs and `instantiate`, `director.loadScene`, Asset Bundles, the `resources.load` rules (assets/resources only, no extension), `.meta`/UUID discipline. |
| `cocos-ui` | Canvas + design resolution and fit policy, `Widget`/`Layout`/`SafeArea`, Label/Sprite/Button practice, panel stacks with input gating, event-driven HUDs, batching-aware layout. |
| `cocos-animation` | Tween chaining and an easing table, cleanup discipline (`Tween.stopAllByTarget`, validity guards, the `onDestroy` set), Animation frame events over hardcoded timers, shared Spine `SkeletonData` and bone budget, squash & stretch. |
| `cocos-physics2d` | Physics2D bootstrap, `RigidBody2D` types, collider shapes and materials, collision groups and the project matrix, `Contact2DType` callbacks, raycasts, debug draw. |
| `cocos-build-publish` | Build targets (web-mobile/desktop, iOS, Android, WeChat, Douyin/TikTok and other mini-game channels, HarmonyOS Next), per-platform texture compression, bundles as subpackages and main-package budgets, a platform-adapter pattern, and a release checklist. |

A category README (`skills/cocos/README.md`) mirrors the other engine groups.

## Added: art-direction discipline — `skills/disciplines/game-art-direction/`

Nekuna's own engine-neutral visual standard, copied in from the house custom skill
`game_art_direction` with only the frontmatter adjusted (name `game-art-direction`;
the Cocos pointer now names `cocos-ui`/`cocos-animation`, plus an English "Not for"
clause). The Chinese body is unchanged: Nekuna design language, art-direction
lock-in workflow, asset families and QA checklist, juice tiers, UI rules, reference
teardown, and the screenshot review loop. `cocos-ui` and `cocos-animation` carry
cross-references back to it as the standard they bind to the engine.

## Patched: router (`router/SKILL.md`)

- Frontmatter description: Cocos Creator added to the detected-engine list.
- §1 fingerprint table: new row 13 — primary signals are a `package.json` carrying
  a `creator` version field or `project.json`, plus `assets/**/*.scene`/`*.prefab`
  with `.meta` sidecars, or TypeScript imports from `'cc'`; skill set root
  `skills/cocos/`.
- §2 classification: `game-art-direction` added to the disciplines list with
  trigger words (art direction, visual style, 审美， 美术方向）; file signals add
  `*.scene`/`*.prefab` with `.meta` sidecars → the Cocos set.
- §3a: a Cocos Creator entry mapping sub-tasks to the six new skills.
- §3b: a disciplines-table row for `game-art-direction`.
- Worked examples: two Cocos rows added (tween-after-destroy; TikTok mini-game
  shipping).

## Patched: wiring the validator requires

- `router/references/routing-table.md`: a Cocos Creator section with per-skill
  triggers, a `game-art-direction` row in the Disciplines table, and a Contents
  entry — the validator requires every skill name to appear here.
- `.claude-plugin/marketplace.json`: the seven new skill paths added to the
  `gamedev` bundle, and `game-art-direction` added to the `disciplines` bundle;
  the bundle description count updated to 86.
- `README.md`: catalog counts updated (86 skills, 13 engines, 10 categories,
  Disciplines 16), a Cocos Creator catalog subsection, a `game-art-direction`
  catalog row, and a "Nekuna fork additions" section. One upstream line was left
  as written: the eval claim about "10 of the 12 engines" describes the upstream
  project's own testing and was not reworded.

## Validation

`python3 scripts/validate-skills.py` — final run: **all checks passed**
(87 skill files validated: 86 skills + router).

- First run failed on 8 problems, all in the new content: backticked project-layout
  paths (`assets/scenes` etc.) in `cocos-nodes-scenes` were read by the validator
  as bundled-resource links (rewritten as plain prose), and the README links to
  this report did not resolve until the report existed. Both classes fixed; no
  upstream skill was modified.
- One warning remains, by design: `game-art-direction` has no `## Gotchas` heading.
  The file is kept as authored (its QA checklist serves that role); warnings do not
  fail the validator.
- Self-checks beyond the validator: every new `SKILL.md`'s frontmatter `name`
  equals its folder name (also enforced by the validator), and every skill the
  router now names (`cocos-typescript`, `cocos-nodes-scenes`, `cocos-ui`,
  `cocos-animation`, `cocos-physics2d`, `cocos-build-publish`,
  `game-art-direction`) exists on disk.

## Attributions

- Upstream pack: gamedev-skills/awesome-gamedev-agent-skills, Apache-2.0
  (`LICENSE`, `NOTICE` in this repo).
- Cocos development knowledge adapted and synthesized from
  hsiaozzz/cocos-creator-skill (MIT) — component/lifecycle discipline, `.meta`
  and `resources.load` rules, publishing checklists.
- Tween/Animation/Spine rules adapted from Wade-DevCode/awesome-coding-skills-cn,
  skill `cocos-creator-tween-anim` (MIT) — `stopAllByTarget` cleanup, frame events
  over hardcoded timers, shared `SkeletonData`, easing practice.
- `game-art-direction`: Nekuna's own standard (authored for this project),
  itself adapted in part from the upstream pack's `create-game-assets`,
  `game-feel` and `game-ui-ux` (Apache-2.0).

## Left incomplete / notes

- `docs/VERSION-SUPPORT.md` still lists only the upstream baselines; the Cocos
  3.8.x baseline is stated in each new skill's Version notes and in
  `skills/cocos/README.md` instead. Adding a row there is a reasonable follow-up.
- `router/references/engine-detection.md` was not extended with the full Cocos
  fingerprint (secondary signals, version-source row); the router body §1 carries
  the primary signals, which is what routing uses first.
- The new Cocos skills ship no bundled `scripts/` or `references/` folders; where
  upstream engine skills bundle a checker, the Cocos skills point at
  `npx tsc --noEmit`, the editor Profiler and debug draw instead.
- No git commit was made; the pack is delivered as working-tree files.
