# Bridge Components Reference

Complete code examples for implementing bridge components on web, iOS, and Android.

## Web-Side Bridge Controller

Install:

```bash
bin/importmap pin @hotwired/hotwire-native-bridge
```

Example controller, place them in `bridge` subfolder:

```js
// app/javascript/controllers/bridge/submit_button_controller.js
import { BridgeComponent } from "@hotwired/hotwire-native-bridge"

export default class extends BridgeComponent {
  static component = "submit-button"
  static targets = ["button"]

  buttonTargetConnected(target) {
    const title = target.textContent || "Submit"
    this.send("connect", { title }, () => {
      // Callback: triggered when native component replies
      target.click()  // Simulate web button click
    })
  }
}
```

Key concepts:
- `static component = "name"` — identifies the paired native component.
- `this.send(event, data, callback)` — sends message to native. Callback fires on `reply`.
- `this.bridgeElement` — helpers for title derivation and click simulation.

### Attaching in HTML

```erb
<%= form_with model: @ticket, data: { controller: "bridge--submit-button" } do |f| %>
  <%= f.submit "Create", data: { bridge__submit_button_target: "button" } %>
<% end %>
```

### Hiding Redundant Web Elements

```css
[data-bridge-components~="submit-button"]
  [data-controller~="bridge--submit-button"] {
  display: none;
}
```

`data-bridge-components` is set on `<html>` by the bridge framework, listing registered native components. CSS only activates when native component is available.

## iOS Native Component

```swift
import HotwireNative
import UIKit

final class SubmitButtonComponent: BridgeComponent {
    override class var name: String { "submit-button" }

    override func onReceive(message: Message) {
        guard let event = Event(rawValue: message.event) else { return }
        switch event {
        case .connect:
            handleConnect(message: message)
        }
    }

    private func handleConnect(message: Message) {
        guard let data: ConnectData = message.data() else { return }
        let button = UIBarButtonItem(
            title: data.title,
            style: .done,
            target: self,
            action: #selector(submitTapped)
        )
        viewController?.navigationItem.rightBarButtonItem = button
    }

    @objc private func submitTapped() {
        reply(to: "connect")  // Triggers web-side callback
    }

    private enum Event: String {
        case connect
    }

    private struct ConnectData: Decodable {
        let title: String
    }
}
```

Register in `AppDelegate`:

```swift
Hotwire.registerBridgeComponents([SubmitButtonComponent.self])
```

## Android Native Component

```kotlin
import dev.hotwire.core.bridge.*

class SubmitButtonComponent(
    name: String,
    private val delegate: BridgeDelegate<HotwireDestination>
) : BridgeComponent<HotwireDestination>(name, delegate) {

    override fun onReceive(message: Message) {
        when (message.event) {
            "connect" -> handleConnect(message)
        }
    }

    private fun handleConnect(message: Message) {
        val data = message.data<ConnectData>() ?: return
        // Add native button (e.g., via Compose or Menu)
        // On tap: reply(to = "connect")
    }

    // IMPORTANT: Clean up native views on disconnect
    override fun onDestroy() {
        // Remove any added native views to prevent duplication
    }

    @Serializable
    data class ConnectData(val title: String)
}
```

Register in `Application` subclass:

```kotlin
Hotwire.registerBridgeComponents(
    BridgeComponentFactory("submit-button", ::SubmitButtonComponent)
)
```

**Android lifecycle:** Always implement `onDestroy()` to remove views. Android does not auto-remove previously added views, leading to duplicates.

## How Bridge Communication Works

1. Web controller calls `this.send(event, data, callback)`.
2. Message is relayed through the WebView bridge to the native component.
3. Native component receives in `onReceive(message:)`.
4. Native component processes and calls `reply(to: event)`.
5. Web controller's callback fires.

If the native component isn't ready when the web controller sends, messages are queued and delivered when the component connects.

## Version Compatibility

`shouldLoad` (inherited from `BridgeComponent`) auto-checks if the native app supports this component. Old native apps without the component → controller doesn't load → web fallback UI is used. This is graceful degradation by default.

## Debugging Bridge Components

- Enable Hotwire debug logging — bridge messages appear in native logs.
- Most bridge complexity is in JavaScript — debug JS first via WebView dev tools.
- Check `data-bridge-components` on `<html>` to see which components are registered.
