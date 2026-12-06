---
name: cocos-build-publish
description: >
  Cocos Creator 3.8.x builds and publishing: web, iOS and Android targets, mini-game
  channels (WeChat, Douyin and TikTok, other quick games), subpackages, texture
  compression and package-size budgets. Use when configuring a build, when a mini-game
  build exceeds its main-package limit, or when a web build loads slowly or shows a
  blank page. Not for store-page pipelines (`steam-publish`, `itch-publish`) or
  runtime asset loading design (`cocos-nodes-scenes`).
---

# Cocos Creator Builds & Publishing (3.8.x)

One project, many targets: the build panel choices (start scene, bundles, compression)
decide whether a channel accepts the package and how fast it starts. Targets
**Cocos Creator 3.8.x** (3.8.8 is the current LTS patch; see Version notes).

## When to use

- Configuring or debugging a build for web-mobile/web-desktop, iOS or Android.
- Shipping to a mini-game channel: WeChat, Douyin/TikTok, or another quick-game
  platform.
- A package that is too large, a first screen that loads slowly, or a build that
  opens to a blank page.

**When _not_ to use:** Steam or itch.io release process → `steam-publish` /
`itch-publish`; how assets are grouped and loaded at runtime → `cocos-nodes-scenes`;
the visual standard the build should present → `game-art-direction`.

## Core workflow

1. **Set the build basics once per target.** In the build panel: the start scene is
   the real entry scene (test scenes excluded), only the scenes the first screen
   needs are in the initial set, and the design resolution/fit policy matches
   `cocos-ui`. Turn `debug` and source maps off for release builds.
2. **Pick texture compression per platform** (table below) instead of shipping the
   editor's PNGs everywhere; it is the largest single package-size lever.
3. **Split content into bundles with the size budget in mind.** First-screen content
   in the main package; levels, skins and late content in Asset Bundles, which
   mini-game channels ship as subpackages. A bundle becomes a subpackage through its
   bundle configuration in the build settings.
4. **Keep platform APIs behind one adapter.** Channel objects (`wx`, `tt`) and store
   APIs are reached through a single `Platform` module that branches on
   `sys.platform` (`sys.Platform.WECHAT_GAME`, `sys.Platform.BYTEDANCE_MINI_GAME`, …).
   Gameplay code calls the adapter, so adding a channel touches one file.
5. **Verify the actual output, not the editor preview.** Serve the web build locally,
   open mini-game output in the channel's developer tools, and run native output on
   a real low-end device. The first console error is the one to chase on a blank page.
6. **Measure first-screen time and package size on the target network/device** and
   record both with the build, so size regressions are visible between releases.

## Platform notes

| Target | Output | Notes |
|--------|--------|-------|
| Web Mobile / Web Desktop | `build/web-mobile`, `build/web-desktop` | Serve over HTTPS; the host needs correct MIME types for `.wasm`/binary assets; gzip/brotli on static files cuts first load substantially. Remote assets can point at a CDN through the build's resource-server setting. |
| WeChat Mini Game | `build/wechatgame` | AppID set in the build config; main package stays within the channel limit (4 MB is the long-standing main-package cap) — subpackages carry the rest. Preview in WeChat DevTools on a real device before upload. |
| Douyin / TikTok Mini Game | `build/bytedance-mini-game` | Same ByteDance target serves Douyin and TikTok mini games; the platform object is `tt`. Preview in the ByteDance developer tools; subpackage strategy mirrors WeChat, review rules differ per channel. |
| Android | `build/android` (native project) | Open in Android Studio; ETC2 textures; ABI split or AAB keeps per-device size down; 16 KB page-size support is handled in 3.8.8 — older 3.8 patches need a check. |
| iOS | `build/ios` (Xcode project) | ASTC textures for A-series chips; permission strings in `Info.plist` filled in before review; verify through TestFlight. |
| HarmonyOS Next | native project | Available from 3.8.5; build with a current 3.8 patch (3.8.8 smooths several audio/fullscreen issues) and sign in DevEco Studio. |
| Other quick games (Alipay, OPPO/vivo/Xiaomi, Huawei) | per-channel targets | Each has its own global object, package limits and review; the adapter pattern in step 4 is what keeps them manageable. |

## Patterns

### 1. Platform branching through one adapter

```typescript
import { sys } from 'cc';

export const Platform = {
    onShow(callback: () => void) {
        if (sys.platform === sys.Platform.WECHAT_GAME) {
            // @ts-ignore channel global, present only in that runtime
            wx.onShow(callback);
        } else if (sys.platform === sys.Platform.BYTEDANCE_MINI_GAME) {
            // @ts-ignore channel global
            tt.onShow(callback);
        }
        // Other targets: no-op or the web visibilitychange equivalent.
    },
};
```

Channel globals exist only inside their runtime; touching `wx` on the web build is a
ReferenceError, which is why the branch lives in exactly one module.

### 2. Local verification of a web build

```bash
# From the project root, after a web-mobile build:
npx serve build/web-mobile
# or
python3 -m http.server 8080 --directory build/web-mobile
```

Open it in a mobile viewport, watch the console's first error, and time the first
interactive frame on a throttled network profile.

### 3. Release checklist (per target)

- Start scene correct; no test/debug scenes in the build.
- Release flags: debug off, source maps off, MD5 cache on for web/CDN targets.
- Package sizes recorded: main package and each subpackage against the channel cap.
- First screen loads within budget on a throttled connection / low-end device.
- Real-device pass: one low-end and one mainstream device, portrait and landscape
  if the game allows both.
- Channel back-office ready: AppID, server domains, category and signing in place.
- Previous releasable build kept for rollback.

## Gotchas

- **Resource trimming can remove dynamically loaded assets.** Build-panel asset
  culling follows static references; paths only ever named in `resources.load`
  strings are invisible to it. Before enabling culling, audit dynamic paths, or
  load those assets through bundles whose contents are explicit.
- **Main-package overflow is a structure problem, not a compression problem.** Once
  the main package passes the channel cap, moving a level or a skin pack into a
  subpackage bundle fixes it; squeezing textures further rarely does.
- **Audio that waits for a gesture.** Mini-game and mobile-web runtimes commonly
  block audio until the first user interaction; start BGM from the first tap
  handler rather than at scene load.
- **A blank native build is usually a failed asset load.** Check the first error in
  the device log (Logcat / Xcode console) before suspecting rendering; `jsb` errors
  carry the JS stack.
- **Editor command-line builds exist but vary by patch.** 3.8.x builds are normally
  driven from the editor GUI; where CI needs automation, `tsc --noEmit` plus asset
  checks can run in CI while the build itself stays a local, recorded step. COCOS 4
  moves building toward its headless CLI; treat that as a migration topic, not a
  3.8 setting.

## Related skills

- `cocos-nodes-scenes` for bundle grouping and runtime loading.
- `cocos-ui` for the design-resolution policy the build must match.
- `prototype-fast` / `game-jam` when the "build" is really a throwaway test.
- `game-art-direction` for the asset budgets that keep packages small.

## Version notes

Last verified: 2026-12-06 against Cocos Creator 3.8.8, the current 3.8 LTS patch.

- Build targets and the ByteDance/WeChat mini-game outputs above are 3.8.x.
  HarmonyOS Next targets start at 3.8.5. Channel package caps are set by the
  channels and change over time — confirm the current cap in the channel's
  developer documentation before a submission build.

Sources: [Creator 3.8 manual](https://docs.cocos.com/creator/3.8/manual/en/),
[Creator 3.8 API](https://docs.cocos.com/creator/3.8/api/en/), and community practice
adapted from hsiaozzz/cocos-creator-skill (MIT).
