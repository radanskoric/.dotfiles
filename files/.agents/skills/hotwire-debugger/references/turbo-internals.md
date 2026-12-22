# Turbo Internals Reference

Key internal structures and events useful for debugging Hotwire applications.

## Session Object

The `Session` is Turbo's center of gravity. Instantiated once, persists across navigations. Holds page-level state and coordinates all observers.

### Three Observers on Session

1. **`linkClickObserver`** — watches for link clicks. Checks followable rules. Creates visits.
2. **`formSubmitObserver`** — watches for form submissions. Takes over via fetch.
3. **`formLinkClickObserver`** — watches for links with `data-turbo-method`. Converts them to form submissions.

### FrameController Reuses Observers

`FrameController` (managing a `<turbo-frame>`) creates the same three observers but scoped to the frame element. Frames behave like mini Turbo Drive instances.

## Followable Link Rules

Turbo follows a link only when ALL of these are true:

- Turbo is enabled on the element (no `data-turbo="false"` ancestor).
- The link is same-origin.
- The `turbo:click` event is not canceled by a listener.

## Visit Actions

- **`advance`** — link clicks. Pushes history. Caches previous page.
- **`replace`** — form submission redirects. Replaces history entry. Caches previous page.
- **`restore`** — back/forward navigation. Restores from cache. No server fetch.

## FormSubmission Lifecycle

1. Confirm (if `data-turbo-confirm` present).
2. Serialize form data.
3. Add CSRF token.
4. Disable submitter.
5. Fire `turbo:submit-start`.
6. Send fetch request.
7. Process response (check for stream content type → handle streams; otherwise redirect/render).
8. Fire `turbo:submit-end`.

## Idiomorph Internals (Morphing)

How idiomorph computes the minimal DOM diff:

1. **ID Map building:** Scans old and new HTML trees. For each node, maps all descendant IDs into an "ID set."
2. **Node matching:** For each new node, scores potential old-tree matches. Shared descendant IDs increase score. "Soft match" checks tag name and key attributes.
3. **Recursive sync:** Once matched, syncs attributes on the old node, then recursively processes children.

Elements with stable, unique IDs (via `dom_id`) give idiomorph strong matching signals. Without IDs, heuristic matching can produce unexpected swaps.

## Stimulus Internals

Stimulus uses a `MutationObserver` on `<html>` to detect `data-controller` attribute additions/removals. For each detected controller:

1. A `Context` is created (one per controller instance).
2. Context sets up feature observers: `ValueObserver`, `TargetObserver`, `OutletObserver`.
3. Controller `connect` callback fires.

When Turbo updates the DOM, `MutationObserver` fires, and Stimulus automatically connects/disconnects controllers.

## Cache Implementation

- Snapshots created with `cloneNode(true)` — HTML only. Event listeners and JS state NOT preserved.
- Snapshot creation is async (`cacheSnapshot` is `async`, not awaited) — doesn't block rendering.
- Creation steps: fire `turbo:before-cache` → clone `body` → store in `SnapshotCache` keyed by URL (anchor stripped).
- Storage: sorted JS array, most recently used first, trimmed to max size (10, not configurable).
- Cloning triggers Stimulus `disconnect` callbacks on all controllers in the cloned tree.
- `<select>` elements lose selected option in clones — Turbo resets them.
- Password inputs cleared for security.

### Cache Usage

- **Back/forward (`popstate`):** Turbo intercepts, restores snapshot, renders. No server fetch.
- **Previews (forward navigation):** Restores snapshot immediately as preview, also fetches server HTML, renders fresh content when ready.
- **Direction tracking:** `popstate` lacks direction. Turbo stores `restorationIndex` per history entry, compares to derive back vs forward. Sets `data-turbo-visit-direction` on `<html>`.

## Key Turbo Events Reference

| Event | When | Useful For |
|-------|------|------------|
| `turbo:click` | Link click intercepted | Confirming interception |
| `turbo:before-visit` | Before navigation starts | Checking visit properties |
| `turbo:visit` | Visit started | Confirming visit action/URL |
| `turbo:before-fetch-request` | Before fetch sends | Inspecting/modifying requests |
| `turbo:before-render` | Before DOM update | Inspecting new content |
| `turbo:render` | After DOM update | Checking renderMethod (morph/replace) |
| `turbo:before-morph-element` | Before each element morph | Debugging morph decisions |
| `turbo:morph` | After morph completes | Confirming morph happened |
| `turbo:before-cache` | Before snapshot creation | Debugging cache content |
| `turbo:frame-missing` | Frame not found in response | Diagnosing frame issues |
| `turbo:submit-start` | Form submission begins | Debugging form handling |
| `turbo:submit-end` | Form submission completes | Checking response status |

## ActionCable Broadcasting Internals

- Stream names are signed with `ActiveSupport::MessageVerifier` — mismatch between `turbo_stream_from` and `broadcast_*_to` means different names, no delivery.
- Broadcasts debounced (~0.5s default). Multiple rapid saves → one broadcast.
- Request-ID deduplication: browser sends `X-Turbo-Request-Id` header. Broadcast includes this ID. Initiating browser ignores broadcast with matching ID.
- Broadcast flow: model save → after_commit → broadcast job enqueued (debounced) → worker executes → ActionCable broadcasts → browser receives → stream element injected → action executed.
