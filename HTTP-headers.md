You can add custom HTTP headers to a Spine by setting them on its HTTPClient.

```swift
spine.HTTPClient.setHeader("User-Agent", to: "My App")
spine.HTTPClient.removeHeader("User-Agent")
```