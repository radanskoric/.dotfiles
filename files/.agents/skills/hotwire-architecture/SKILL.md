---
name: hotwire-architecture
description: >
  Plan and structure Hotwire applications for maintainability. Use when designing new
  Hotwire-powered projects or features, decomposing UI into Turbo Frames, deciding how
  to split JavaScript across Stimulus controllers, choosing between Turbo Drive morphing
  vs Frames vs Streams, and planning real-time collaborative features. Produces a detailed
  implementation plan. Keywords: Hotwire, Turbo, Stimulus, architecture, planning, Rails.
metadata:
  author: Radan Skorić
  version: "1.0"
---

# Hotwire Architecture

Plan Hotwire applications during the design phase. Produces implementation plans consumed by the Hotwire Implementation skill.

## Core Principle

Start with a fully functional plain HTML application, then enhance with Hotwire. This forces clean endpoint design (each does one thing), proper redirect flows, and simple views. Hotwire composes these independently correct pieces into a richer experience.

## Choosing the Right Turbo Primitive

Use this decision procedure in order:

1. **Does this action affect the whole page or redirect to a different page?** → Use **Turbo Drive** (with morphing if redirecting to the same URL). This is the default — lowest effort, lowest complexity.
2. **Is the result scoped to one section of the page?** → Use a **Turbo Frame**. Wrap the section in `<turbo-frame>`, give it its own endpoint.
3. **Do you need to update multiple specific, unrelated targets?** → Use **Turbo Streams**. More complex — couples the response to specific DOM structure.
4. **Does the change need to reach users who didn't initiate it?** → Add **ActionCable broadcasting** (refresh or targeted streams over WebSocket).

Always default to the simplest option. Only reach for more precise tools when the simpler ones produce noticeably worse UX.

### Performance/Complexity Spectrum

Drive+Morph (simplest) → Frames → Streams → Stimulus enhancement → Full JS framework (most complex)

## Decomposing UI into Turbo Frames

1. Identify independent page segments (navigation, content areas, forms, sidebars, item lists).
2. Each frame maps to its own endpoint/action — one endpoint, one concern.
3. Use remote frames (`src` attribute, eager or lazy) to assemble complex pages from independent endpoints.
4. Use `dom_id` for all frame IDs — never construct IDs by hand. For repeated components, define a helper method for the ID scheme.
5. Plan for frame-breaking scenarios:
   - Action should navigate away → `target: "_top"`.
   - Action affects another frame → `data-turbo-frame="other_id"`.
   - Action affects the whole page from within a frame → `turbo_stream.refresh` as escape hatch.

## Designing Stimulus Controller Boundaries

Stimulus is a thin adapter layer, not a rendering framework. Before creating a controller, ask: *"Can this be pushed to the backend and delivered via a Turbo Frame?"* If yes, skip the controller.

Design controllers as small, focused, reusable primitives:
- Single responsibility per controller.
- Pull configuration from HTML via Values and Targets — no hard-coded selectors.
- Use `nameTargetConnected`/`nameTargetDisconnected` for resilience to DOM changes.

### Controller Collaboration (choose deliberately)

1. **Indirect via HTML (default):** Multiple controllers react independently to shared DOM state. Most maintainable.
2. **Browser events:** One dispatches, others listen. Good for page-wide concerns. Sender doesn't know receivers.
3. **Stimulus outlets:** Direct method calls between controllers. Good for parent-child relationships. Tighter coupling but easier to debug.

## Real-Time and Collaborative Features

1. Subscribe in views: `turbo_stream_from @record`.
2. Broadcast from models: `broadcasts_refreshes` (simplest) or targeted `broadcast_*_to` methods.
3. Account for broadcast debouncing (~0.5s default) and request-id deduplication.
4. Plan morph-prevention for interactive UI elements that should survive broadcast-driven refreshes (`data-turbo-permanent` or custom `data-turbo-prevent-morph` attribute).

## URL Structure Considerations

- **General:** Follow REST principles. Aim to use the same structure that would be used for a plain HTML application.
- **Turbo Cache:** Key is URL without anchor. 10-snapshot limit. Distinct states need distinct URLs when caching matters.
- **Hotwire Native:** Different URLs = different native screens. Same-URL actions = in-place updates.
- **Frames:** Each remote frame needs its own URL endpoint.

## Legacy Migration Strategy

*Only use if migrating a mature, legacy application to Hotwire. Ignore for new applications.*

1. Add Turbo dormant: `Turbo.session.drive = false`, `Turbo.session.history.stop()`, `Turbo.setFormMode("optin")`.
2. Introduce Frames/Streams/Stimulus locally where they simplify existing code.
3. Expand frame usage → move assets to `<head>` → expand Turbo features → Drive per-page → morphing → Drive globally.
4. Each step delivers independent value. You can stop anywhere.
5. Prioritize by ROI: areas with planned features > high developer pain > uncertain evolution.

## Gotchas

- Turbo Streams responses are more complex to maintain than Drive+Morph — don't reach for them first.
- Large monolithic Stimulus controllers that replicate SPA patterns become unmaintainable — split early.
- URL structure affects caching, native mobile screens, and frame targeting — design it intentionally.
- Neglecting morph-prevention on interactive elements causes UI state loss during broadcasts.
- Big-rewrite migrations fail — always deliver incremental value at each step.

## Do / Don't

**Do:**
- Start with a JS-free mental model before adding Hotwire enhancements.
- Design each endpoint to do one thing and each view to render one thing.
- Use `dom_id` for all frame IDs. Expand ids structure as needed but always keep them consistent.
- Default to Drive+Morph; reach for Frames/Streams only when needed.
- Push UI logic to the backend whenever possible.

**Don't:**
- Start with Turbo Streams when a full-page refresh with morphing would suffice.
- Create large, monolithic Stimulus controllers.
- Split form logic between server rendering and frontend mutation.
- Attempt a big-rewrite migration.
