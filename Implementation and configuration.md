The easiest way to use JSONAPI is via a singleton. JSONAPI exposes a singleton via `JSONAPI.sharedInstance`. If you want to use multiple JSONAPIs in your application, or if you don't want to use singletons, you can do this by creating separate instances using `JSONAPI(baseURL: String)`. However, you cannot use the convenience functions without a singleton.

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