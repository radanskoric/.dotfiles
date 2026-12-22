---
name: hotwire-implementation
description: >
  Implement Hotwire-powered UI features in Rails applications. Use when building with
  Turbo Drive, Turbo Frames, Turbo Streams, Turbo Morphing, ActionCable broadcasts,
  or Stimulus controllers. Contains specific implementation procedures, code patterns,
  and gotchas. Use after creating an architecture plan with the Hotwire Architecture skill.
  Keywords: Hotwire, Turbo, Stimulus, Rails, implementation, Turbo Frames, Turbo Streams,
  morphing, ActionCable, broadcasting, system testing.
metadata:
  author: Radan Skorić
  version: "1.0"
---

# Hotwire Implementation

Implement Hotwire-powered UI in Rails. For detailed code examples and API reference, see [references/turbo.md](references/turbo.md), [references/stimulus.md](references/stimulus.md), and [references/testing.md](references/testing.md).

## Canonical References

- `turbo-rails` helpers: https://github.com/hotwired/turbo-rails
- `turbo-rails` API: https://rubydoc.info/github/hotwired/turbo-rails
- `stimulus-rails`: https://github.com/hotwired/stimulus-rails

Turbo related helpers (`turbo_frame_tag`, `turbo_stream.*`, `broadcasts_refreshes`) come from `turbo-rails` gem, not Rails itself.

## Turbo Drive

Turbo Drive intercepts links and forms automatically. Key procedures:

1. **Form submissions must redirect on success (2xx).** Return 422 (`:unprocessable_entity`) for validation errors. This is non-negotiable — Turbo expects it.
2. Use `data-turbo-method="delete"` on links for non-GET requests (creates hidden form).
3. Use `data-turbo-confirm="message"` for confirmation dialogs. Customize via `Turbo.config.forms.confirm` (must return Promise). Does NOT work on plain GET links — add `data-turbo-method="get"` as workaround.
4. Disable Turbo per-element: `data-turbo="false"` (nestable, innermost wins).
5. Programmatic navigation: `Turbo.visit("/path")` or `Turbo.visit("/path", { action: "replace" })`.

## Turbo Frames

1. Wrap content in `turbo_frame_tag` using `dom_id` for IDs.
2. Response must contain a matching `<turbo-frame id="...">`.
3. Remote frames: set `src:` for eager-loading; add `loading: "lazy"` for lazy.
4. Break out: `target: "_top"` for full-page, `data-turbo-frame="other_id"` for another frame.
5. Monitor `turbo:frame-missing` event for error tracking (ignore 5xx).
6. `data-turbo-permanent` with unique `id` preserves elements across all updates.

## Turbo Streams

1. Eight actions: append, prepend, replace, update, remove, before, after, refresh.
2. Use `respond_to { |f| f.turbo_stream }` — Turbo auto-sets Accept header.
3. Use `_all` variants with CSS selectors for multiple targets.
4. Use `turbo_stream.refresh` to break out of a frame context.
5. Define custom stream actions instead of inline JS — extend `Turbo::Streams::TagBuilder` (Ruby) and `Turbo.StreamActions` (JS). Action functions use `this.getAttribute(...)` for data.

## Turbo Morphing

1. Enable: `turbo_refreshes_with method: :morph, scroll: :preserve` in layout `<head>` (before `yield :head`).
2. Triggers only on: full-page navigation + same URL + replace action + morph enabled.
3. Verify: listen to `turbo:render`, check `event.detail.renderMethod`.
4. Add custom logic to prevent specific elements from morphing: listen to `turbo:before-morph-element`, cancel if element has `data-turbo-prevent-morph`.
5. Use `dom_id` on all repeated elements — the morphing implementation (powered by idiomorph npm package) relies on stable IDs for accurate matching.
6. To respond to the initiating user directly with a refresh action: `turbo_stream.refresh request_id: nil`. If request_id is not cleared, initiating user will ignore the refresh.

**`data-turbo-permanent` vs `data-turbo-prevent-morph`:** Permanent prevents ALL updates (frames, morphs, Drive). Prevent-morph (custom) prevents only morph — element still responds to frames/streams. Use prevent-morph for interactive UI.

## ActionCable Broadcasting

1. Subscribe: `turbo_stream_from @record` in views.
2. Broadcast: `broadcasts_refreshes` in model (simplest). Or `broadcast_refresh_later_to` for manual control.
3. Stream names: records use `to_gid_param`, strings use `to_param`.
4. Debouncing: ~0.5s default. Bypass via `Turbo::Streams::BroadcastStreamJob.perform_later`.
5. Request-id deduplication: initiating browser ignores its own broadcasts automatically.

## Stimulus Controllers

1. Generate: `bin/rails generate stimulus name`.
2. Lifecycle: `initialize` (once) → `connect` (each DOM insert) → `disconnect` (each removal). These fire multiple times due to Turbo updates.
3. **Prefer `nameTargetConnected`/`nameTargetDisconnected` over setup in `connect`** — robust to DOM changes.
4. Also **prefer `nameOutletConnected`/`nameOutletDisconnected` over setup in `connect`** — robust to DOM changes.
5. Use `nameValueChanged(current, previous)` for reactive behavior — fires on init and on changes.
6. State discipline: store minimal state in controllers. HTML is the source of truth. Values sync bidirectionally with `data-*` attributes.
7. For POST without forms: use `requestjs-rails` npm package.

### Advanced Composition

- **Indirect via HTML (default):** Multiple controllers on same element, each reacting independently.
- **Events:** `this.dispatch("name", { detail, bubbles: true, cancelable: true })`. Stimulus auto-prefixes with controller identifier. Listen via `data-action="identifier:name->other#method"` or manual listeners in connect/disconnect.
- **Outlets:** `static outlets = ["other"]`, select with `data-controller-other-outlet="selector"`. Call methods directly. Use `[data-controller='other']` as selector (avoids CSS class coupling).

**CustomEvent gotcha:** Does NOT bubble by default. Always set `bubbles: true`.

## Turbo Cache

- Stores last 10 snapshots (HTML clone only — no JS state, no event listeners).
- Clears on any form submission. Manual: `Turbo.cache.clear()`.
- Fix preview flashing by cleaning transient UI state before caching:
  1. `data-turbo-temporary` on ephemeral elements (flash messages).
  2. Clean up in Stimulus `disconnect` (close menus, hide tooltips).
  3. Listen to `turbo:before-cache` for app-wide cleanup.
  4. Last resort: `<meta name="turbo-cache-control" content="no-cache">` or `no-preview`.

## System Testing

1. Always assert stable state before continuing — use Capybara's built-in waiting (`assert_text`, `within`, `click_on`).
2. Test collaboration: `Capybara.using_session("other_user")`.
3. Wrap broadcast-triggering actions in `perform_enqueued_jobs`. Keep dependent assertions INSIDE the block (debounce handling).
4. WebSocket timing: use `connect_turbo_cable_stream_sources` when needed.
5. Never use `sleep` — always wait on observable conditions.

## Gotchas

- Successful form submissions MUST redirect. Returning 2xx HTML without redirect breaks Turbo.
- `data-turbo-confirm` doesn't work on plain GET links — add `data-turbo-method="get"`.
- Beware that Turbo silently no-ops if a stream target selector matches nothing — no error, no warning.
- `cloneNode(true)` in cache only copies HTML — JS state and event listeners are lost.
- GET requests must be idempotent — prefetching sends speculative GET requests on hover.
- `assert_no_text` trivially passes for strings never present — typos create false confidence.
- Broadcast debouncing (~0.5s) means rapid saves coalesce — tests may need the assertion inside `perform_enqueued_jobs`.

## Do / Don't

**Do:**
- Return 422 for validation errors, redirect on success.
- Use `dom_id` for all frame IDs and morphing anchors.
- Use `nameTargetConnected` callbacks instead of setup in `connect`.
- Use `nameOutletConnected` callbacks instead of setup in `connect`.
- Use `nameValueChanged` callbacks to process stimulus values.
- Clean up transient UI in `disconnect` or `turbo:before-cache`.
- Prefix custom events to avoid collisions.
- Keep assertions inside `perform_enqueued_jobs` for broadcast tests.

**Don't:**
- Forget the redirect after successful form submissions.
- Use `data-turbo-permanent` when you only need morph-prevention.
- Rely on JS state surviving cache restores.
- Use `sleep` in system tests.
- Mutate server state on GET requests.
- Send inline JavaScript via responses — use custom stream actions.
