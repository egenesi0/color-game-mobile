# iOS: what's needed to continue

Signed App Store builds now run in CI: see [`IOS-RELEASE.md`](IOS-RELEASE.md).

Everything for iOS is already in the repo (`ios/` project, plugins, `native/bridge.js`),
but it has **never been built or run**: iOS builds need macOS + Xcode, and this
project is developed on Linux. The CI Simulator build (Phase 6) proves it compiles;
device testing needs a Mac or xtool (see [`IOS-XTOOL.md`](IOS-XTOOL.md)).

## What I need from you

| Need | For | Required now? |
|---|---|---|
| A Mac (or the `macos-latest` GitHub runner, Phase 6) with **Xcode 26+** | building, iOS Simulator testing | Yes, to check Phase 3 and 4 on iOS |
| Free Apple ID signed into Xcode | running on your own iPhone (7-day builds) | Optional |
| **Apple Developer Program** membership ($99/yr) | TestFlight, App Store, 1-year signing | Only before release |
| App Store Connect app record for `com.egenesio.colorgame` | TestFlight / release | Only before release |

The Simulator does **not** need a paid account.

## Steps on the Mac

```bash
git clone --recurse-submodules <color-game-app repo> && cd color-game-app
npm ci
npm run ios          # build web → cap sync → opens Xcode
```

In Xcode: pick an iPhone simulator → Run. (Capacitor 8 uses Swift Package
Manager, so no CocoaPods step.)

## Phase 3 checks still to do on iOS

- [ ] App launches, splash hides once the game appears.
- [ ] Status bar icons are dark in light theme, light in dark theme, and flip when toggling.
- [ ] Notch / Dynamic Island: the nav sits below it; the home indicator doesn't cover
      the footer (`env(safe-area-inset-*)`).
- [ ] No text selection / callout on long-press, no rubber-band bounce.
- [ ] Mid-game, swipe to home → reopen: game is paused (tiles hidden), time kept.
- [ ] Force-quit (swipe up in app switcher) → reopen: theme, language and best score kept.
- [ ] Haptics need a real iPhone (the Simulator has none).

## Known iOS-specific risks to watch

- `overscroll-behavior: none` stops bounce on iOS 16+. If bounce still appears,
  add `WKWebView.scrollView.bounces = false` in a small view controller tweak.
- Status bar style: Capacitor needs `UIViewControllerBasedStatusBarAppearance = YES`
  (the default in the generated `Info.plist`).
