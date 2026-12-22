# Stimulus Reference

Detailed code examples and API patterns for Stimulus controllers, composition, and advanced usage.

## Controller Structure

```js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["output"]
  static values = { url: String, count: { type: Number, default: 0 } }

  connect() {
    // Called each time the controller element enters the DOM
  }

  disconnect() {
    // Called each time the controller element leaves the DOM
    // Clean up: remove timers, close connections, reset UI state
  }

  greet() {
    this.outputTarget.textContent = `Count: ${this.countValue}`
  }
}
```

## Targets

Declare and locate elements:

```js
static targets = ["input", "output"]

// Accessors:
this.inputTarget      // First matching element (raises if none)
this.inputTargets     // All matching elements
this.hasInputTarget   // Boolean
```

HTML:

```html
<div data-controller="search">
  <input data-search-target="input" type="text">
  <div data-search-target="output"></div>
</div>
```

### Target Connected/Disconnected Callbacks

Prefer these over setup in `connect` — robust to DOM changes from Turbo updates:

```js
inputTargetConnected(element) {
  // Runs when an input target enters the DOM
}

inputTargetDisconnected(element) {
  // Runs when an input target leaves the DOM
}
```

### Outlet Connected/Disconnected Callbacks

Prefer these over setup in `connect` — robust to DOM changes from Turbo updates:

```js
cardOutletConnected(element) {
  // Runs when a card outlet enters the DOM
}

cardOutletDisconnected(element) {
  // Runs when a card outlet leaves the DOM
}
```

## Values

Typed values with optional defaults, synced bidirectionally with `data-*` attributes:

```js
static values = {
  url: String,
  count: { type: Number, default: 0 },
  active: { type: Boolean, default: false }
}
```

HTML:

```html
<div data-controller="loader" data-loader-url-value="/api/data" data-loader-count-value="5">
```

### Value Changed Callback

```js
countValueChanged(current, previous) {
  // Called on initialization and whenever the value changes
  this.outputTarget.textContent = current
}
```

Updating `this.countValue` updates the HTML attribute. External changes to the attribute (by Turbo, morphing, or another controller) trigger the callback. Callback is also triggered if the value is already present when the controller connects.

## Actions

Bind DOM events to controller methods:

```html
<div data-controller="search">
  <input data-action="input->search#filter" type="text">
  <button data-action="click->search#clear">Clear</button>
</div>
```

### Default Events (no event name needed)

- `click` for buttons, links, most elements
- `input` for input/textarea
- `change` for select
- `submit` for form

### Advanced Action Syntax

```html
<!-- Keyboard filter -->
<input data-action="keydown.esc->modal#close">

<!-- Global event (on window) -->
<div data-action="resize@window->board#layout">

<!-- Action options -->
<a data-action="click->nav#follow:prevent">  <!-- calls preventDefault() -->
<div data-action="click->list#select:stop">   <!-- calls stopPropagation() -->

<!-- Action parameters -->
<button data-action="click->item#update"
        data-item-id-param="42"
        data-item-status-param="done">
```

Access parameters:

```js
update({ params: { id, status } }) {
  // id = "42" (String), status = "done" (String)
}
```

## POST Requests Without Forms

Use `requestjs-rails`:

```js
import { post } from "@rails/request.js"

export default class extends Controller {
  async toggle() {
    await post("/tickets/42/toggle", { responseKind: "turbo-stream" })
  }
}
```

## Composition via Browser Events

Dispatch from one controller:

```js
this.dispatch("changed", {
  detail: { value: this.countValue },
  bubbles: true,
  cancelable: true
})
```

Stimulus `dispatch` auto-prefixes with controller identifier (e.g., `counter:changed`).

Manual dispatch (when you want a custom prefix):

```js
this.element.dispatchEvent(new CustomEvent("app:status-changed", {
  bubbles: true,
  cancelable: true,
  detail: { online: true }
}))
```

**Important:** `CustomEvent` does NOT bubble by default. Always set `bubbles: true`.

### Listening via data-action

```html
<div data-action="counter:changed->display#update">
```

### Listening via Manual Listeners

```js
connect() {
  this.handleChange = (event) => { /* ... */ }
  document.addEventListener("app:status-changed", this.handleChange)
}

disconnect() {
  document.removeEventListener("app:status-changed", this.handleChange)
}
```

Use arrow-function fields or `.bind(this)` to preserve `this` context.

### When to Use Which

- `data-action`: wiring visible/customizable in HTML. Start here if unsure.
- Manual listeners: controller should "just work" when attached, or listening to many events.

## Composition via Outlets

One controller references and calls methods on another:

```js
static outlets = ["form"]

addTicket() {
  this.formOutlet.show()  // Direct method call
}
```

HTML:

```html
<div data-controller="column"
     data-column-form-outlet="[data-controller='form']">
</div>
```

Accessors:

- `this.formOutlet` — First matching (raises if none).
- `this.formOutlets` — All matching.
- `this.hasFormOutlet` — Boolean.

Callbacks:

```js
formOutletConnected(outlet, element) { /* ... */ }
formOutletDisconnected(outlet, element) { /* ... */ }
```

### Key Differences from Targets

- Outlets can be anywhere on the page (not limited to controller's subtree).
- Outlets are controller instances — call public methods directly.

### Selector Best Practice

Avoid CSS classes that may change. Select by controller attribute: `[data-controller='form']`.

## Building Reusable Controllers

1. Eliminate assumptions — pull config from HTML via Values and Targets.
2. Use callbacks — prefer `nameTargetConnected`, `nameOutletConnected`, and `nameValueChanged` over `connect`.
3. Degrade gracefully — check `hasNameTarget`, use `nameTargetConnected` for late-arriving targets.
4. Keep `connect` minimal — wiring only.
5. Use `disconnect` for leftover cleanup.
