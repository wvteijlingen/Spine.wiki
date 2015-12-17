Spine uses a `NetworkClient` to communicate with the remote API. By default it uses the `HTTPClient` class.

## Customising HTTP headers of the default client
The `NetworkClient` class supports setting HTTP headers as follows:

```swift
(spine.networkClient as! HTTPClient).setHeader("User-Agent", to: "My App")
(spine.networkClient as! HTTPClient).removeHeader("User-Agent")
```

## Using a custom network client
You can use a custom client by subclassing `HTTPClient` or by creating a class that implements the `NetworkClient` protocol. Pass an instance of this class when instantiating a Spine:

```swift
var customClient = CustomNetworkClient()
var spine = Spine(baseURL: NSURL(string:"http://example.com")!, networkClient: customClient)
```
