# System Testing Hotwire Applications Reference

Detailed patterns and code examples for testing Hotwire applications with Capybara.

## Core Rule

Always assert stable state before continuing. After any action that triggers a Turbo transition, wait for user-visible evidence that the transition completed.

## Capybara's Built-in Waiting

These helpers automatically wait and retry:

- `within(selector)` — waits for selector to exist.
- `click_on(text)` — waits for matching button/link.
- `fill_in(label, with:)` — waits for field.
- `assert_text(text)` — waits for text to appear.
- `assert_no_text(text)` — waits for text to disappear.

**Warning:** `assert_no_text` trivially passes for strings never present. Typos create false confidence.

## Testing Collaborative Features

Use multiple Capybara sessions:

```ruby
Capybara.using_session("other_user") do
  visit board_path
  assert_no_text "Updated title"
end

# Primary session makes a change
perform_enqueued_jobs do
  fill_in "Title", with: "Updated title"
  click_on "Save"

  Capybara.using_session("other_user") do
    assert_text "Updated title"  # Waits for broadcast
  end
end
```

## Background Jobs and Broadcasts

Broadcasts are delivered via background jobs. They don't run automatically in tests.

Wrap broadcast-triggering actions in `perform_enqueued_jobs`:

```ruby
perform_enqueued_jobs do
  click_on "Update Ticket"
  # ... assertions that depend on the broadcast
end
```

**Critical:** Keep dependent assertions INSIDE the block. Turbo-rails debounces broadcasts (~0.5s). Capybara's waiting keeps the block open long enough for the debounced job to be enqueued and performed.

## WebSocket Connection Timing

WebSocket connections may not be established when a broadcast fires:

```ruby
connect_turbo_cable_stream_sources
```

`turbo-rails` patches `visit` to call this automatically. If navigating via clicking (not `visit`), call it explicitly.

## Never Use `sleep`

`sleep` guesses timing, is unreliable, and slows the suite. Always wait on observable conditions.
