---
name: hotwire-explainer
description: >
  Analyse and explain existing Hotwire implementations. Use when asked to explain how a
  Hotwire-powered UI works, trace how pages update, identify which parts are server-rendered
  vs client-enhanced with Stimulus, or understand the structure of Turbo Frame and Stream
  interactions. Produces clear explanations of data flow and component relationships.
  Keywords: Hotwire, Turbo, Stimulus, explain, analyse, architecture review, code reading.
metadata:
  author: Radan Skorić
  version: "1.0"
---

# Hotwire Explainer

Analyse and explain existing Hotwire implementations. For detailed internals of each mechanism, see [references/mechanisms.md](references/mechanisms.md).

## Explanation Procedure

When asked to explain a Hotwire implementation, follow this procedure:

1. **Identify active Hotwire layers:** Which of these are present? Turbo Drive, Turbo Frames, Turbo Streams, Turbo Morphing, Stimulus controllers, ActionCable broadcasts.
2. **Trace the data flow:** User action → Turbo interception → fetch → response processing → DOM update.
3. **Map frame/stream boundaries:** Which `<turbo-frame>` elements exist? Which endpoints serve them? Where do streams target?
4. **Identify server vs client split:** What is server-rendered HTML? What is enhanced with Stimulus?
5. **Note relevant Turbo events** that affect the behavior.

## How to Identify Each Layer

### Turbo Drive
Active by default in Rails. Look for: absence of `data-turbo="false"` on ancestors. Links and forms are intercepted automatically. Check for `turbo_refreshes_with` in layout head (morphing enabled).

### Turbo Frames
Look for: `<turbo-frame id="...">` or `turbo_frame_tag` in views. Links/forms inside scope to the frame. Remote frames have `src` attribute. `_top` targeting breaks out to full page.

### Turbo Streams
Look for: `.turbo_stream.erb` view files, `respond_to` blocks with `format.turbo_stream`, `turbo_stream.*` helper calls. Check Content-Type of responses (`text/vnd.turbo-stream.html`). Custom actions defined in initializers + `Turbo.StreamActions`.

### Turbo Morphing
Look for: `turbo_refreshes_with method: :morph, scroll: :preserve` in layout head. Redirect patterns that return to same URL. `data-turbo-permanent` or `data-turbo-prevent-morph` on elements.

### ActionCable Broadcasts
Look for: `turbo_stream_from` in views (subscriptions), `broadcasts_refreshes` or `broadcasts_to` in models, `broadcast_*_to` calls. Check for `data-turbo-permanent`/`data-turbo-prevent-morph` on elements protected from broadcast updates.

### Stimulus Controllers
Look for: `data-controller`, `data-action`, `data-*-target`, `data-*-value` attributes in HTML. Controller files in `app/javascript/controllers/`.

## How Each Mechanism Works (Summary)

### Turbo Drive
Intercepts links/forms → fetch full HTML → diff `<head>` (preserve unchanged assets) → replace/morph `<body>`. The `window`, `document`, and `<html>` persist. Check `Turbo.config.drive.enabled` in JavaScript in the context of the loaded page.

### Turbo Frames
`<turbo-frame>` scopes navigation. Click inside frame → fetch → extract matching frame from response → swap content. FrameController reuses same observers as Drive, scoped to the frame element — "Drive inside a box."

### Turbo Streams
`<turbo-stream>` custom elements execute DOM operations on insertion. `connectedCallback` reads action → dispatches to `StreamActions` method → removes self. Delivered via HTTP form responses or WebSocket broadcasts.

### Turbo Morphing
Instead of replacing `<body>`, computes minimal diff using idiomorph. Triggers on: full-page navigation + same URL + replace action + morph enabled. Uses ID maps for accurate node matching.

### ActionCable Broadcasts
`turbo_stream_from` renders `<turbo-cable-stream-source>` → WebSocket subscription. Model changes → background job → ActionCable broadcasts → browser receives stream action → executes. Request-id deduplication prevents double-updating the initiating user.

### Stimulus Controllers
`MutationObserver` on `<html>` detects `data-controller` → creates Context → wires observers (values, targets, outlets) → calls `connect`. Auto-disconnects when elements are removed by Turbo updates. Check if `Stimulus` is defined in JavaScript context.

## Explaining Controller Composition

Identify which pattern is in use:

- **Multiple `data-controller` values, no cross-references** → indirect composition via shared DOM state. Most common.
- **`data-action` referencing prefixed events** (e.g., `modal:close->page#refresh`) → event-based composition.
- **`data-*-outlet` attributes and `static outlets`** → outlet-based composition (direct method calls).

## Explaining Cache Behavior

Turbo stores last 10 page snapshots (HTML clone only). Back/forward restores instantly. Forward navigation shows cached "preview" then fetches fresh content. Cache clears on any form submission. Look for: `turbo-cache-control` meta tags, `data-turbo-temporary`, cleanup in `disconnect`/`turbo:before-cache`.

## Gotchas When Explaining

- Turbo does NOT render HTML — it only delivers and swaps server-rendered HTML.
- Turbo Frames and Turbo Streams are different mechanisms with different triggers and scoping.
- A single interaction may involve multiple mechanisms (Drive + Streams + Stimulus together).
- Stimulus controllers auto-connect/disconnect as Turbo updates the DOM — this is by design.
- Cache affects navigation behavior — don't overlook it when explaining what the user sees.
- `data-turbo-permanent` elements persist across all updates — note them when explaining what doesn't change.

## Do / Don't

**Do:**
- Start explanations from the plain HTML baseline, then show how each layer enhances it.
- Trace the complete data flow: user action → interception → fetch → response → DOM update.
- Identify frame/stream/morph boundaries explicitly.
- Explain which parts are server-rendered vs. Stimulus-enhanced.
- Note relevant Turbo events.

**Don't:**
- Say Turbo renders HTML — it only delivers and swaps it.
- Conflate Frame updates with Stream actions.
- Ignore the cache layer when explaining navigation.
- Overlook `data-turbo-permanent` elements.
- Assume all updates come from one mechanism.
