# Turbo Reference

Detailed code examples and API patterns for Turbo Drive, Frames, Streams, Morphing, and ActionCable broadcasting.

## Turbo Drive Code Patterns

### Form Submission Pattern

```ruby
def create
  @ticket = Ticket.new(ticket_params)
  if @ticket.save
    redirect_to @ticket  # 2xx must redirect
  else
    render :new, status: :unprocessable_entity  # 4xx for validation errors
  end
end
```

### Data Attributes

- `data-turbo="false"` — Disable Turbo for element subtree. Nestable; `data-turbo="true"` re-enables.
- `data-turbo-method="delete"` — Non-GET link (creates hidden form under the hood).
- `data-turbo-confirm="Are you sure?"` — Confirmation dialog. Customize via `Turbo.config.forms.confirm` (receives message, returns Promise resolving to true/false).
- `data-turbo-temporary` — Element removed before caching. Use for flash messages.
- `data-turbo-submits-with="Saving..."` — Changes submit button text during submission.

Submit buttons are auto-disabled during submission. Events: `turbo:submit-start`, `turbo:submit-end`.

## Turbo Frames Code Patterns

### Creating Frames

```erb
<%= turbo_frame_tag dom_id(@ticket) do %>
  <!-- frame content -->
<% end %>

<%= turbo_frame_tag dom_id(@ticket, :edit) do %>
  <!-- edit form for this ticket -->
<% end %>
```

### Remote Frames

```erb
<%# Eager loading: fetches immediately %>
<%= turbo_frame_tag "sidebar", src: sidebar_path %>

<%# Lazy loading: fetches when visible %>
<%= turbo_frame_tag "sidebar", src: sidebar_path, loading: "lazy" %>
```

### Programmatic Frame Loading

```js
Turbo.visit("/tickets/42/edit", { frame: "ticket_42" })
```

### Frame Error Monitoring

```js
document.addEventListener("turbo:frame-missing", (event) => {
  if (event.detail.response.status >= 500) return
  console.error("Frame missing", {
    url: event.detail.response.url,
    status: event.detail.response.status,
    frameId: event.target.id
  })
})
```

### FrameRenderer Details

- Autoscroll: frame with `autoscroll` attribute scrolls into view after swap.
- Autofocus: first `autofocus` element in frame receives focus after swap.
- Script evaluation: scripts in frame responses evaluated by default. `data-turbo-eval="false"` to skip.

## Turbo Streams Code Patterns

### Stream Templates

```erb
<%= turbo_stream.append "tickets" do %>
  <%= render @ticket %>
<% end %>

<%= turbo_stream.replace dom_id(@ticket) do %>
  <%= render @ticket %>
<% end %>

<%= turbo_stream.remove dom_id(@ticket) %>

<%# Multiple actions in one response %>
<%= turbo_stream.append "tickets" do %>
  <%= render @ticket %>
<% end %>
<%= turbo_stream.update "ticket_count", "#{@tickets.count} tickets" %>
```

### Controller Pattern

```ruby
def create
  @ticket = Ticket.new(ticket_params)
  if @ticket.save
    respond_to do |format|
      format.turbo_stream  # renders create.turbo_stream.erb
      format.html { redirect_to @ticket }
    end
  else
    render :new, status: :unprocessable_entity
  end
end
```

### Multi-Target Streams

```erb
<%= turbo_stream.replace_all ".notification", "" %>
```

### Custom Stream Actions

Ruby side — extend the tag builder:

```ruby
# app/helpers/turbo_stream_actions_helper.rb
module TurboStreamActionsHelper
  def redirect_to(url)
    action :redirect_to, nil, url
  end
end
Turbo::Streams::TagBuilder.prepend(TurboStreamActionsHelper)
```

JavaScript side — define the handler:

```js
// app/javascript/application.js
Turbo.StreamActions.redirect_to = function () {
  Turbo.visit(this.getAttribute("target"))
}
```

Usage:

```erb
<%= turbo_stream.redirect_to new_ticket_path %>
```

Action functions receive no parameters. Use `this` (the `<turbo-stream>` element) and `this.getAttribute(...)` for data.

## Turbo Morphing Code Patterns

### Enabling Morphing

In layout `<head>`, before `yield :head`:

```erb
<%= turbo_refreshes_with method: :morph, scroll: :preserve %>
```

### Verifying Morphing

```js
document.addEventListener("turbo:render", (event) => {
  console.log("Render method:", event.detail.renderMethod) // "morph" or "replace"
})
```

### Selective Morph Prevention

```js
document.addEventListener("turbo:before-morph-element", (event) => {
  if (event.target.hasAttribute("data-turbo-prevent-morph")) {
    event.preventDefault()
  }
})
```

```erb
<div data-turbo-prevent-morph>
  <!-- Survives morphs, still responds to frame/stream updates -->
</div>
```

### Broadcast Refresh Including Self

```erb
<%= turbo_stream.refresh request_id: nil %>
```

Without `request_id: nil`, the initiating browser ignores the refresh (deduplication).

## ActionCable Broadcasting Code Patterns

### Subscribing

```erb
<%= turbo_stream_from @board %>
<%= turbo_stream_from "notifications" %>
<%= turbo_stream_from @board, "tickets" %>
```

### Model Broadcasting

```ruby
class Ticket < ApplicationRecord
  broadcasts_refreshes              # broadcast refresh on changes
  broadcasts_refreshes_to :board    # broadcast to specific stream
  broadcasts_to :board              # targeted append/replace/remove
end

# Manual:
after_update_commit -> { broadcast_refresh_later_to board }
after_create_commit -> { broadcast_append_to board, target: "tickets" }
```

### Stream Naming

- Records: `to_gid_param` (e.g., `gid://app/Board/1`).
- Strings: `to_param`.
- Multiple objects: concatenated.
- Names are signed with `ActiveSupport::MessageVerifier`.

### Bypass Debouncing

Normal broadcasting runs 0.5 seconds later, to avoid multiple broadcasts from same action. Use this to bypass debouncing and broadcast immediately:

```ruby
Turbo::Streams::BroadcastStreamJob.perform_later(stream_name, content)
```

## Turbo Cache Details

- Snapshots created with `cloneNode(true)` — HTML only.
- Cache size: last 10 snapshots. Not configurable.
- Cache key: URL without anchor (`#fragment` stripped).
- `<select>` elements lose selected option in clones — Turbo resets them.
- Password inputs cleared for security.
- `data-turbo-visit-direction` set on `<html>`: `forward`, `back`, `none`. Useful for animations.

### Disabling Cache

```js
Turbo.session.history.stop()   // disable entirely
Turbo.cache.clear()            // clear manually
```

Per-page:

```html
<meta name="turbo-cache-control" content="no-cache">    <!-- all cache behavior -->
<meta name="turbo-cache-control" content="no-preview">  <!-- previews only -->
```
