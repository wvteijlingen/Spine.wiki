Swift-json-api exposes a simple interface for fetching resources of a single resource type. If you use the library as a singleton, you get access to easy convenience methods sub

provides a simple interface for finding records of a single type through the store object's find method. Internally, the store uses find, findAll, and findQuery based on the supplied arguments.

## Promises
All fetch operations are asynchronous and return futures using the [BrightFutures](https://github.com/Thomvis/BrightFutures) futures library. This makes it easy to chain requests and respond to success or failure. See the `BrightFutures` documentation on how to use futures.

The returned futures contain one or multiple resources and an optional object containing metadata about the response.

## Fetching resources
You can fetch resources by using the `find`, `findOne` and `findAll`class function of the resource class you want to fetch.

```swift
// Fetch a single post with ID 1
Post.findOne("1").onSuccess { resource, meta in
    println("Fetched resource \(resource.first!.resourceID)")
}.onFailure: { error in
    println(error)
}

// Fetch multiple posts with IDs 1, 2, and 3
Post.find(["1", "2", "3"]).onSuccess { resources, meta in
    println("Fetched \(resources.count) posts")
}.onFailure: { error in
    println(error)
}

// Fetch all posts
Post.findAll().onSuccess { resources, meta in
    println("Fetched \(resources.count) posts")
}.onFailure: { error in
    println(error)
}
```

## Complex fetches using a Query
More complex fetches can be performed using the `Query` class. A query can be configured with 'where' filters, sideloading, sparse fieldsets, sorting and much more.

The following example fetches all posts that have 8 or more up votes and have a specified author, sideloading the post author, comments and the comments authors.

```swift
let query = Query(resourceType: "posts")
    .include(["author", "comments", "comments.author"]) // Sideload relationships
    .whereProperty("upvotes", greaterThanOrEqualTo: 8) // Only with 8 or more upvotes
    .whereRelationship("author", isOrContains: user) // Where the author is a given user
    
query.findResources().onSuccess { resources, meta in
    println("Fetched \(resources.count) posts")
}.onFailure: { error in
    println(error)
}
```

## Fetching related resources
Related resources can be fetched using the `findRelated` method or using a `Query`.

```swift
// Assuming 'post' is a fetched resource, fetch its author

// Using findRelated
post.findRelated("author")

// Using a query
let query = Query(resource: post, relationship: "author")
query.findResources().onSuccess { resources, meta in
    println("Fetched \(resources.count) authors")
}.onFailure: { error in
    println(error)
}
```

## Fetching resources without using a singleton
All of the above operations are convenience operations that work on a JSONAPI singleton instance. If you do not wish to use a singleton, the following functions are available on each JSONAPI instance:

```swift
let api = JSONAPI(baseURL: "http://api.example.com/v1")

// Fetch a single post with ID 1 
api.fetchResourceWithType("posts", ID: "1").onSuccess { resource, meta in
    println(resource)
}.onFailure: { error in
    println(error)
}

// Fetch the author of a post
api.fetchResourcesForRelationship("author", ofResource: post).onSuccess { resources, meta in
    println(resources)
}.onFailure: { error in
    println(error)
}

// Execute a query
api.fetchResourcesForQuery(query).onSuccess { resources, meta in
    println(resources)
}.onFailure: { error in
    println(error)
}
```