---
name: hotwire-native
description: >
  Build native iOS and Android mobile applications from a Hotwire web app using Hotwire Native.
  Use when wrapping a Rails/Hotwire web application in a native shell, setting up iOS or Android
  projects, configuring path-based screen presentation, implementing bridge components for native
  UI controls, or adapting server-rendered content for mobile. Keywords: Hotwire Native, iOS,
  Android, Swift, Kotlin, WebView, bridge components, path configuration, mobile, native app.
metadata:
  author: radanskoric
  version: "1.0"
---

# Hotwire Native

Build native iOS/Android apps from a Hotwire web application. For platform-specific setup code and bridge component examples, see [references/ios-android-setup.md](references/ios-android-setup.md) and [references/bridge-components.md](references/bridge-components.md).

## Core Mindset

Hotwire Native wraps an existing web app in a native shell with WebView. Everything that works in mobile web (Drive, Frames, Streams, Stimulus, broadcasts) works inside the native WebView without extra work. This is a **reuse problem, not a rewrite problem**.

Only basic Swift (iOS) or Kotlin (Android) knowledge is needed. Most development time is on the web side.

## Mobile UI Mental Model

This translation is essential:

- **Full-page Turbo Drive navigation** (new URL) → **push a new screen** onto the native stack.
- **Back navigation** → **pop the screen** from the stack.
- **Frame/Stream updates** (same URL, partial update) → **in-place update** within the current screen. No new screen pushed.

**Critical rule:** Different URLs = different screens. Same-URL updates = same screen. At minimum two stacks exist: main stack + modal stack.

## Setup Procedure

1. Create iOS/Android project with Hotwire Native dependency.
2. Configure the root view controller (iOS `SceneDelegate`) or activity (Android `HotwireActivity`) to load your web app's root URL.
3. **Include trailing `/` in root URL.** Mismatch between `http://localhost:3000` and `http://localhost:3000/` causes duplicate screen pushes on initial load.
4. For Android: use `10.0.2.2` as localhost alias, add INTERNET permission and `usesCleartextTraffic="true"` for local dev.

See [references/ios-android-setup.md](references/ios-android-setup.md) for complete setup code.

## Server-Side Enhancements (No Native Code)

Use `hotwire_native_app?` (from `turbo-rails`, checks User-Agent) to adapt:

1. Add `hotwire-native` class to `<html>`: `<html class="<%= 'hotwire-native' if hotwire_native_app? %>">`.
2. Use CSS to hide redundant web UI: `html.hotwire-native h1.page-title { display: none; }` (native sets title from `<title>` tag).
3. Free WebView capabilities: consolidated sessions, native file uploads, persistent cookies.

## Path Configuration

JSON file controlling screen presentation by URL pattern.

1. Structure: `settings` (app-specific) + `rules` (array of pattern→properties). Rules evaluated in order; later overrides earlier.
2. Key property: `context: "modal"` presents URL as modal overlay.
3. Load both bundled (fallback) and remote (server-hosted, enables OTA updates) configurations.
4. **Create separate endpoints per platform and version:** `ios_v1`, `android_v1`, etc.

### Platform Differences

| Aspect | iOS | Android |
|--------|-----|---------|
| Query string matching | Can be disabled | Always on (use regex) |
| Default catch-all rule | Optional | Recommended |
| Pull-to-refresh | Built-in | Via `pull_to_refresh_enabled` property |

## Converting Web Flows to Native Modals

Path config only applies to full-page navigations. Frame navigations are invisible to the native shell.

**Procedure for elevating a frame link to a native modal:**

1. Make the link target `_top` in native: `data: { turbo_frame: (hotwire_native_app? ? "_top" : dom_id(record)) }`.
2. Make the frame's form target `_top` in native: `turbo_frame_tag @record, target: ("_top" if hotwire_native_app?)`.
3. Redirect to parent page in native after success: `redirect_to hotwire_native_app? ? root_path : @record`.
4. Use `respond_to` for format-specific responses when web needs streams but native needs redirect.

## Bridge Components

Bridge web-controlled behavior with native-rendered UI. Two parts: web-side Bridge controller (Stimulus extending `BridgeComponent`) + native-side Bridge component (Swift/Kotlin).

**Procedure:**

1. Install `@hotwired/hotwire-native-bridge` (`bin/importmap pin @hotwired/hotwire-native-bridge`).
2. Create web controller extending `BridgeComponent` with `static component = "name"`.
3. Use `this.send(event, data, callback)` to communicate. Native calls `reply(to:)` to trigger callback.
4. Implement native component (Swift subclass or Kotlin subclass). Register with `Hotwire.registerBridgeComponents(...)`.
5. Hide redundant web elements: `[data-bridge-components~="name"] [data-controller~="bridge--name"] { display: none; }`.

**Version compatibility:** `shouldLoad` (inherited) auto-checks if native app supports the component. Old apps gracefully fall back to web UI.

**Android lifecycle:** Always clean up in `onDestroy()` — Android does not auto-remove added views, causing duplicates.

See [references/bridge-components.md](references/bridge-components.md) for complete code examples.

## Debugging

1. **First question:** Is it a web bug or native bug? Reproduce on mobile web browser first.
2. Enable debug logging: iOS `Hotwire.config.debugLoggingEnabled = true`; Android `Hotwire.config.debugLoggingEnabled = BuildConfig.DEBUG`.
3. Attach web dev tools: iOS via Safari Develop menu; Android via `chrome://inspect/#devices`.
4. Multiple WebViews exist (main + modal stack) — treat as separate tabs in dev tools.
5. If navigation feels wrong, trace `visitProposedToLocation` (adapter method for visit decisions).

## Gotchas

- Trailing `/` in root URL is critical — omitting it causes navigation bugs.
- Path configuration only applies to full-page navigations — frame updates are invisible to native.
- Android does not auto-remove bridge views on disconnect — always implement `onDestroy()` cleanup.
- iOS and Android path config handle query strings differently — test both platforms.
- Old native app versions won't have new bridge components — always keep web fallback functional.
- `hotwire_native_app?` checks User-Agent — if you cache responses, vary by User-Agent or use CSS-only approach.

## Do / Don't

**Do:**
- Include trailing `/` in root URLs.
- Use CSS-based `hotwire-native` class approach for conditional styling.
- Create separate path config endpoints per platform and version.
- Handle `onDestroy` lifecycle on Android bridge components.
- Keep web fallback correct for older native app versions.
- Reproduce bugs on mobile web before investigating native code.

**Don't:**
- Assume all users are on the latest native app version.
- Use frame navigation for flows the native shell should intercept — use `_top`.
- Write native code where server-side CSS/HTML changes suffice.
- Serve identical path configuration to both platforms unless behavior is identical.
- Forget that WebView session is shared — auth state persists across screens.
