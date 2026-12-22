# iOS and Android Setup Reference

Complete setup code for creating Hotwire Native applications on both platforms.

Some steps need to be performed by the user in Xcode or Android Studio, give them detailed instructions for those steps.

## iOS Setup

### Prerequisites

- Xcode 15+
- iOS App project with Storyboard interface, Swift language, UIKit App Delegate lifecycle

### Adding Hotwire Native

1. File → Add Package Dependencies
2. URL: `https://github.com/hotwired/hotwire-native-ios`
3. Select the `HotwireNative` package product

### SceneDelegate Configuration

Replace `SceneDelegate.swift`:

```swift
import HotwireNative
import UIKit

let rootURL = URL(string: "http://localhost:3000/")!

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    private let navigator = Navigator()

    func scene(
        _ scene: UIScene,
        willConnectTo session: UISceneSession,
        options connectionOptions: UIScene.ConnectionOptions
    ) {
        guard let windowScene = scene as? UIWindowScene else { return }
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = navigator.rootViewController
        window?.makeKeyAndVisible()
        navigator.start()
        navigator.route(rootURL)
    }
}
```

### Path Configuration Loading (iOS)

In `AppDelegate`:

```swift
Hotwire.loadPathConfiguration(from: [
    .file(Bundle.main.url(forResource: "path-configuration", withExtension: "json")!),
    .server(URL(string: "\(rootURL)/api/hotwire_native/ios_v1/path_configuration")!)
])
```

Option to ignore query strings:

```swift
Hotwire.config.pathConfiguration.matchQueryStrings = false
```

### Enable Debug Logging (iOS)

In `AppDelegate`, inside `application(_:didFinishLaunchingWithOptions:)`:

```swift
Hotwire.config.debugLoggingEnabled = true
```

### Inspecting WebView (iOS)

Safari → Develop menu → Select simulator → Select page. Multiple WebViews may appear (main + modal stack).

## Android Setup

### Prerequisites

- Android Studio Ladybug+
- Empty Views Activity template, Kotlin, Minimum SDK API 28, Kotlin DSL (Gradle)

### Adding Dependencies

In `build.gradle.kts` (app module):

```kotlin
dependencies {
    implementation("dev.hotwire:core:1.1.0")
    implementation("dev.hotwire:navigation-fragments:1.1.0")
}
```

### Layout Configuration

Replace `activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.fragment.app.FragmentContainerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/main_nav_host"
    android:name="dev.hotwire.navigation.navigator.NavigatorHost"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:defaultNavHost="true" />
```

### MainActivity Configuration

Replace `MainActivity`:

```kotlin
import dev.hotwire.core.turbo.config.Hotwire
import dev.hotwire.navigation.activities.HotwireActivity

class MainActivity : HotwireActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }

    companion object {
        // 10.0.2.2 is Android emulator's alias for localhost
        val rootURL = "http://10.0.2.2:3000/"
    }
}
```

### Required Manifest Settings

```xml
<uses-permission android:name="android.permission.INTERNET" />

<application
    android:usesCleartextTraffic="true"
    ... >
```

`usesCleartextTraffic` is for local dev HTTP. Restrict for production.

### Path Configuration Loading (Android)

In `Application` subclass:

```kotlin
Hotwire.loadPathConfiguration(
    context = this,
    location = PathConfiguration.Location(
        assetFilePath = "json/path-configuration.json",
        remoteFileUrl = "${MainActivity.rootURL}/api/hotwire_native/android_v1/path_configuration"
    )
)
```

Android does NOT have a query-string-ignore option. Use regex patterns that account for query strings.

Add a default catch-all rule as the first rule.

### Enable Debug Logging (Android)

In `Application.onCreate`:

```kotlin
Hotwire.config.debugLoggingEnabled = BuildConfig.DEBUG
Hotwire.config.webViewDebuggingEnabled = BuildConfig.DEBUG
```

### Inspecting WebView (Android)

Chrome → `chrome://inspect/#devices` → Find WebView → Click "inspect".

## Path Configuration JSON Example

```json
{
  "settings": {},
  "rules": [
    {
      "patterns": [".*"],
      "properties": {
        "context": "default"
      }
    },
    {
      "patterns": ["/new$", "/edit$"],
      "properties": {
        "context": "modal"
      }
    }
  ]
}
```

Rules evaluated in order; later rules override earlier ones. Patterns are regex matched against URL path.

## Publishing Checklist

- Select correct base URL per build environment (iOS compiler directives, Android build config fields).
- Ensure production web site is deployed and stable.
- Signing (iOS certificates/profiles, Android keystore) and app icons are mandatory.
- Validate with TestFlight (iOS) / Play internal testing (Android) before public release.
