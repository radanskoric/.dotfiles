---
name: hotwire-debugger
description: >
  Debug Hotwire applications systematically. Use when investigating bugs in Turbo Drive,
  Turbo Frames, Turbo Streams, Turbo Morphing, ActionCable broadcasts, or Stimulus controllers.
  Contains specific debugging procedures, breakpoint locations in Turbo source, and diagnostic
  checklists. Keywords: Hotwire, Turbo, Stimulus, debugging, breakpoints, DevTools, ActionCable,
  morphing, WebSocket.
metadata:
  author: radanskoric
  version: "1.0"
---

# Hotwire Debugger

Reference skill for debugging Hotwire applications. Use when investigating an active bug. For detailed Turbo internals and event reference, see [references/turbo-internals.md](references/turbo-internals.md).

## Debugging Process

1. **Reproduce** the issue reliably.
2. **Isolate** the cause using the checklists below.
3. **Fix** the cause and verify.

Browser DevTools is mandatory. Key tabs: Elements, Console, Sources, Network.

## Setup: Make Turbo Source Readable

Switch to unminified Turbo for debugging. In `config/importmap.rb`:

```ruby
pin "@hotwired/turbo-rails", to: "turbo.js"  # not turbo.min.js
```

Don't avoid stepping into library source — it's the fastest path to truth.

## Debugging Turbo Page Updates

When the page doesn't update as expected.

**Procedure:**
1. In Elements tab, right-click the affected element → "Break on":
   - **Subtree modifications** — best general-purpose option, good for morph stepping.
   - **Attribute modifications** — useful for frame-related issues.
   - **Node removal** — least useful (usually means node missing in new HTML).
2. Trigger the bug.
3. Use the **Call Stack** to navigate execution and inspect locals.

## Debugging Turbo Morphing

Most complex update path. Avoid breakpoint spam:

1. First pause *before* morphing starts (see breakpoint locations below).
2. While paused, add DOM modification breakpoints on elements you care about.
3. Resume — breakpoints now fire only during the actual morph.

**Key breakpoint locations** (search in Sources with Cmd+Shift+F):
- `"turbo:morph"` → find `renderElements` method (where morph runs).
- `shouldMorphPage =` → inside `PageView#renderPage` (confirms morph path is taken).
- `linkClicked=` → link interception callback (when "not even calling server").

**Verify render method:**
```js
document.addEventListener("turbo:render", (e) => console.log(e.detail.renderMethod))
```

If "replace" when expecting "morph", check: same URL before/after? Visit action is `replace`? Morph meta tags present?

## Debugging Server Communication

### First: Eliminate Cache

```js
Turbo.session.history.stop()
```

If bug disappears → cache is involved. See cache debugging below.

### Request Problems

Symptoms: wrong HTTP verb, Turbo didn't intercept.

- **All-roads-lead-here breakpoint:** `Navigator#proposeVisit`.
- **Link-specific:** `LinkInterceptor#linkClicked` → step into `shouldInterceptLinkClick` (why not intercepted) or `linkClickIntercepted` (how request constructed).

### Frame Content Missing

Checklist:
1. Network tab → find the request.
2. Check `Turbo-Frame` request header — matches expected frame ID?
3. Response tab → contains matching `<turbo-frame id="...">`?
4. Rails logs — correct template/layout?

### Turbo Streams Not Updating

Checklist:
1. Verify `Content-Type: text/vnd.turbo-stream.html` (not `text/html`).
2. Inspect stream markup for typos in actions/targets.
3. Set breakpoint in `StreamActions` method. Common issue: `this.targetElements` empty (wrong selector).

**Critical:** Turbo silently no-ops if target matches nothing. No error, no warning.

## Debugging ActionCable Broadcasts

1. Network tab → filter **WS** → select `cable` → **Messages** subtab.
2. Filter pings: Chromium regex `^(?!.*"type":"ping").*$`.
3. **Messages missing** → backend not broadcasting (check model callbacks, job queue, stream name match).
4. **Messages arrive, UI doesn't update** → stream execution issue (use StreamActions breakpoints, check target selectors).

Key internals: stream names are signed (mismatch = no delivery), broadcasts debounced (~0.5s), request-id deduplication suppresses broadcast for initiating browser.

## Debugging Stimulus

### Controller did something unexpected
Your code, not Stimulus. Use console.log / breakpoints in controller methods.

### Controller did nothing
Usually typos in `data-*` attributes. Stimulus silently ignores.

**Enable debug mode:**
```js
Stimulus.debug = true
```

Logs controller lifecycle (initialize/connect/disconnect) and action invocations.

**Workflow:** mentally list expected events → compare to debug output → filter Console by controller name.

If controller doesn't appear in logs → `data-controller` attribute is wrong. If connects but action doesn't fire → check `data-action` syntax, event name, and element placement within controller.

**Tools:** Hotwire Dev Tools browser extension, Stimulus LSP for editor integration.

## Debugging Turbo Cache

Symptoms: stale content on back navigation, preview flashing, unexpected UI state on navigation.

1. Disable cache: `Turbo.session.history.stop()` or `<meta name="turbo-cache-control" content="no-cache">`.
2. If bug disappears → cache-related.
3. **Preview flashing:** cached snapshot has transient UI state. Fix: clean up in `disconnect`, `turbo:before-cache`, or use `data-turbo-temporary`.
4. **Stale after non-form mutation:** call `Turbo.cache.clear()` manually (cache only auto-clears on form submission).

## Gotchas

- Turbo silently no-ops on missing stream targets — always verify target selectors first.
- Cache can masquerade as server communication problems — disable it early in investigation.
- Morph breakpoints fire excessively — always pause before morph first, then add element breakpoints.
- Single-browser broadcast testing won't show effects due to request-id deduplication — use two sessions.
- Broadcast debouncing (~0.5s) causes timing confusion in manual testing.
- `cloneNode(true)` only copies HTML — JS state and event listeners gone after cache restore.

## Do / Don't

**Do:**
- Step into Turbo/Stimulus source code — fastest path to truth.
- Use DOM modification breakpoints as primary investigation tool.
- Eliminate Turbo Cache first when debugging unexpected content.
- Check `Turbo-Frame` header and response body for frame-missing bugs.
- Verify Content-Type for stream issues.
- Enable `Stimulus.debug = true` when controllers seem inactive.
- Inspect WebSocket messages before debugging broadcast JS.

**Don't:**
- Spend hours searching online if stepping into code would answer faster.
- Set element breakpoints before pausing at morph entry point.
- Assume cache is not involved — always test with cache disabled first.
- Debug native code before confirming bug isn't web-reproducible.
- Forget that Turbo silently no-ops on missing stream targets.
