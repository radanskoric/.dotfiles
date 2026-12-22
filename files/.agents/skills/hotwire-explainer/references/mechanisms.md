# Hotwire Mechanisms Reference

Detailed explanations of how each Hotwire mechanism works internally. Use when deeper understanding is needed to explain an implementation.

## Turbo Drive Internals

### Session and Observers

At the center is the `Session` object, instantiated once and persistent across navigations. It coordinates three observers:

1. **`linkClickObserver`** — intercepts link clicks.
2. **`formSubmitObserver`** — intercepts form submissions.
3. **`formLinkClickObserver`** — intercepts links with `data-turbo-method` (converts to form submissions).

### Followable Link Rules

Turbo follows a link only when ALL are true:
- Turbo enabled on the element (no `data-turbo="false"` ancestor).
- Same-origin link.
- `turbo:click` event not canceled.

### Navigation Flow

Observer detects event → `Navigator#proposeVisit` → `Visit` created → fetch → response rendered.

### Head Diffing

Turbo diffs `<head>` at the node level. Unchanged assets (scripts, stylesheets) are preserved — not re-downloaded or re-parsed. Changed elements are added/removed. This is why navigation feels fast.

### Prefetching

`LinkPrefetchObserver` starts loading on 100ms hover. Uses a single-entry `PrefetchCache`. Only GET links. Extensible via `turbo:before-fetch-request` event.

## Turbo Frames Internals

### "Drive Inside a Box"

`FrameController` (the custom element controller) creates the same three observers as Turbo Drive but scoped to the frame element. Links and forms inside a frame are intercepted by the frame's observers, not the session's.

### Frame Navigation Flow

1. Click inside frame → frame's observer intercepts.
2. Fetch request sent with `Turbo-Frame` header containing frame ID.
3. Server returns full HTML page.
4. Turbo extracts `<turbo-frame id="matching_id">` from response.
5. Swaps extracted content into existing frame.

The server doesn't need to know it's serving a frame — it renders the full page. Turbo extracts the relevant part.

### Remote Frames

Frames with `src` attribute render a `<turbo-frame>` placeholder. On connect (or viewport entry for lazy), the frame fetches its content from the `src` URL. Each remote frame is an independent HTTP request — enabling parallel loading.

### Missing Frame Handling

If the response doesn't contain a matching frame, Turbo renders "Content missing" and fires `turbo:frame-missing`. The frame's `src` becomes the response URL.

## Turbo Streams Internals

### Custom Element Lifecycle

`<turbo-stream>` is a custom HTML element. Its `connectedCallback` fires when inserted into DOM:

1. Reads `action` attribute.
2. Dispatches to `StreamActions[action]` method.
3. The action method locates target elements via `this.targetElements` (uses `target` attribute as ID selector or `targets` as CSS selector).
4. Performs the DOM operation (append, replace, etc.).
5. Removes itself from the DOM.

### Delivery via HTTP

When a form response has `Content-Type: text/vnd.turbo-stream.html`, Turbo treats the body as stream actions. Multiple `<turbo-stream>` elements can be in one response.

### Delivery via WebSocket

`<turbo-cable-stream-source>` custom element manages the ActionCable subscription. When a message arrives, it creates `<turbo-stream>` elements from the message content and inserts them into the DOM, triggering `connectedCallback`.

### Custom Actions

Custom actions are defined on `Turbo.StreamActions`. Action functions receive no parameters — `this` is the `<turbo-stream>` element. Use `this.getAttribute(...)` for data.

## Turbo Morphing Internals

### When Morphing Activates

ALL conditions must be true:
1. Full-page navigation (not frame).
2. New URL equals current URL.
3. Visit action is `replace`.
4. `<meta name="turbo-refresh-method" content="morph">` present.

### Idiomorph Algorithm

1. **ID Map building:** Scan both old and new trees. For each node, build a set of all descendant IDs.
2. **Node matching:** For each new child, score potential old-tree matches. Shared descendant IDs increase score significantly. "Soft match" (same tag name + key attributes) provides baseline score.
3. **Best match selection:** Highest-scoring old node becomes the match. If no match exceeds threshold, the old node is removed and new node inserted.
4. **Recursive sync:** Sync attributes on matched node, then recursively process children using the same algorithm.

### Why Stable IDs Matter

Elements with `dom_id`-generated IDs give idiomorph strong, unambiguous matching signals. Without IDs, idiomorph relies on tag-name and attribute heuristics which can match wrong nodes — especially in lists of similar elements.

### Morph Prevention

- `data-turbo-permanent` + unique `id`: element is completely skipped during morphing (and all other updates).
- `turbo:before-morph-element` event: fires before each element is morphed. `event.preventDefault()` skips that element. Used with custom `data-turbo-prevent-morph` attribute for selective prevention.

## ActionCable Broadcasting Internals

### Subscription Flow

1. View renders `turbo_stream_from @record` → outputs `<turbo-cable-stream-source>` with signed stream name.
2. Custom element connects → opens WebSocket to ActionCable → subscribes to `Turbo::StreamsChannel` with signed stream name.
3. Server verifies signature, establishes subscription.

### Broadcast Flow

1. Model saves → `after_commit` callback fires.
2. Broadcast job enqueued (debounced ~0.5s by default via `Turbo::Streams::BroadcastStreamJob`).
3. Worker executes job → `ActionCable.server.broadcast(stream_name, content)`.
4. ActionCable delivers to all subscribers.
5. Browser receives → `<turbo-cable-stream-source>` creates stream elements → inserts into DOM → actions execute.

### Stream Name Signing

Names signed with `ActiveSupport::MessageVerifier`. Prevents users from subscribing to arbitrary streams by manipulating HTML.

### Request-ID Deduplication

Browser sends `X-Turbo-Request-Id` header with form submissions. Broadcast includes this ID. Initiating browser recognizes its own ID and ignores the broadcast (already updated via HTTP response).

### Debouncing

Default ~0.5s. Multiple rapid model saves produce one broadcast. Bypass by scheduling `Turbo::Streams::BroadcastStreamJob` directly.

## Stimulus Internals

### Controller Discovery

Stimulus installs a `MutationObserver` on `<html>`. Watches for `data-controller` attribute additions/removals anywhere in DOM.

### Controller Lifecycle

1. `data-controller` attribute detected.
2. Controller class looked up by identifier.
3. `Context` created (one per instance).
4. Context sets up: `ValueObserver` (watches `data-*-value` attributes), `TargetObserver` (watches `data-*-target`), `OutletObserver` (watches outlet selectors).
5. Controller instantiated, `initialize()` called (once).
6. `connect()` called.

On element removal: `MutationObserver` detects → `disconnect()` called → Context torn down.

### Why Turbo Integration Is Automatic

When Turbo swaps HTML (frame update, morph, cache restore), DOM nodes are added/removed. `MutationObserver` detects these changes and Stimulus connects/disconnects controllers accordingly. No explicit integration needed.

### Value Sync

Values are bidirectionally synced with `data-*` attributes:
- Setting `this.nameValue = x` updates the HTML attribute.
- External changes to the attribute (by Turbo, morphing, another controller) trigger `nameValueChanged` callback.
- Stimulus's `ValueObserver` uses `MutationObserver` internally to detect attribute changes.

## Turbo Cache Internals

### Snapshot Creation

Before navigating away:
1. `turbo:before-cache` event fires.
2. `<body>` cloned via `cloneNode(true)` — HTML only. No event listeners, no JS state.
3. Cloning triggers Stimulus `disconnect` on all controllers in the cloned tree.
4. Clone stored in `SnapshotCache` keyed by URL (anchor stripped).
5. Storage: sorted array, most recently used first, max 10 entries.
6. Creation is async — doesn't block rendering.

### Cache Usage

- **Back/forward:** Turbo listens to `popstate`. Restores snapshot. No server fetch. Direction derived from stored `restorationIndex`.
- **Previews:** On forward navigation to cached URL, shows snapshot immediately as preview, fetches fresh content, renders when ready.

### Invalidation

- Cache clears entirely on any form submission (non-GET request).
- "Read your own writes" guarantee: after you mutate, you won't see stale cached pages.
- Manual clear: `Turbo.cache.clear()`.
