Spine comes with a very rudimentary logging system. Each logging domain can be configured with a certain log level:

```swift
Spine.setLogLevel(.Debug, forDomain: .Spine)
Spine.setLogLevel(.Info, forDomain: .Networking)
Spine.setLogLevel(.Warning, forDomain: .Serializing)
```

## Log domains
* Spine: The main Spine component.
* Networking: The networking component, requests, responses etc.
* Serializing: The (de)serializing component.

## Log levels
* Debug
* Info
* Warning
* Error
* None