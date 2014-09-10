JSONAPI can be used as a singleton or as a separate instance. The singleton is exposed via `JSONAPI.sharedInstance`. If you want to use multiple JSONAPIs in your application, or if you don't want to use singletons, you can do this by creating separate instances using `JSONAPI(baseURL: String)`. However, you cannot use the convenience functions without a singleton.

## Deciding on singleton vs non-singleton
The recommended way to use JSONAPI is via the singleton. It enables a lot of convenience functions which generally clean up your code. There are cases where using a singleton is not possible though. For example when you need to connect to multiple APIs. Or maybe you just don't want to use singletons. JSONAPI can be used without a singleton, but you need to use your own JSONAPI instance to start operations.

You can also use both a singleton and a separate instance. All the convenience methods will use the singleton, while you are still able to use the other instance using its instance methods.


## Configuring the API base URL

### Using the singleton
```
JSONAPI.sharedInstance.endPoint = "http://api.example.com/v1"
```

### Without singleton
```
let api = JSONAPI(baseURL: "http://api.example.com/v1")
api.sharedInstance.endPoint = "http://api.example.com/v1"
```