The easiest way to use Spine is via a singleton. Spine exposes a singleton via `Spine.sharedInstance`. If you want to use multiple Spines in your application, or if you don't want to use singletons, you can do this by creating separate instances using `Spine(endPoint: String)`. However, you cannot use the convenience functions without a singleton.

## Configuring Spine

### API endpoint
```
Spine.sharedInstance.endPoint = "http://api.example.com/v1"
```