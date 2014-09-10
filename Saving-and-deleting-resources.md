## Promises
All save and delete operations are asynchronous and return futures using the `BrightFutures` futures library. This makes it easy to chain requests and respond to success or failure. See the `BrightFutures` documentation on how to use futures.

## Saving resources
A resource can be saved by calling the `saveInBackground` function on a resource instance.

Extra care MUST be taken regarding related resources. Saving does not automatically save any related resources. You must explicitly save these yourself beforehand. Related resources that are not saved beforehand will not be linked when saving the parent resource.

```swift
post.saveInBackground().onSuccess { resource in
    println("Save succesful")
}.onFailure: { error in
    println(error)
}
```

## Deleting resources
A resource can be deleted by calling the `deleteInBackground` function on a resource instance. Deleting does not cascade on the client.

```swift
post.deleteInBackground().onSuccess {
    println("Delete succesful")
}.onFailure: { error in
    println(error)
}
```

## Saving and deleting without using a singleton
All of the above operations are convenience operations that work on a JSONAPI singleton instance. If you do not wish to use a singleton, the following functions are available on each JSONAPI instance:

```swift
let api = JSONAPI(baseURL: "http://api.example.com/v1")

// Save a resource
api.saveResource(post).onSuccess { resource in
    println("Save succesful")
}.onFailure: { error in
    println(error)
}

// Delete a resource
api.saveResource(post).onSuccess {
    println("Delete succesful")
}.onFailure: { error in
    println(error)
}
```