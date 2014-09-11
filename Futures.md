All operations that communicate with the server are asynchronous and return futures using the [BrightFutures](https://github.com/Thomvis/BrightFutures) futures library. This makes it easy to chain requests and respond to success or failure. See the `BrightFutures` documentation on how to use futures.

## Responding to success or failure
You can add success and failure callbacks using the `onSuccess` and `onError` methods. For example:

```swift
Post.fetchOne("1").onSuccess { resource, meta in
    println("Success")
}.onFailure { error in
    println(error)
}
```

## Chaining fetch requests using futures
Sometimes you want to traverse a tree of related resources. For example: you first need to fetch a post, then its comments, then the author of the first comment. Instead of nesting three fetch requests you can use futures to chain these requests. This has several advances over nesting:
* It cleans up your code and avoids 'callback pyramids'
* It allows you to have one error handler that will be called when one of the requests fail

An example of the above situation would look like this:

```swift
Post.fetchOne("1").flatMap { resource, meta -> Future<Resources, Meta?> in
    return resource.findRelated("comments")
}.flatMap { resources, meta -> Future<Resources, Meta?> in
    return resources.first!.findRelated("author")
}.onSuccess {resources, meta in
    let author = resources.first as Author
    println("Successfully loaded author")
}.onFailure { error in
    println("Failure fetching post, comments, or author")
}
```