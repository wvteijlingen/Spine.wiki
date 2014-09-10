Swift-json-api exposes a simple interface for fetching resources of a single resource type. If you use the library as a singleton, you get access to easy convenience methods sub

provides a simple interface for finding records of a single type through the store object's find method. Internally, the store uses find, findAll, and findQuery based on the supplied arguments.

## Fetching resources
You can fetch resources by using the `find`, `findOne` and `findAll`class function of the resource class you want to fetch.

```swift
Post.findOne("1") // Fetch a single post with ID 1
Post.find(["1", "2", "3"]) // Fetch multiple posts with IDs 1, 2, and 3
Post.findAll() // Fetch all posts
```

## Complex fetches using a Query
More complex fetches can be performed using the `Query` class. A query can be configured with 'where' filters, sideloading, sparse fieldsets, sorting and much more.

The following example fetches all posts that have 8 or more up votes and have a specified author, sideloading the post author, comments and the comments authors.

```swift
let query = Query(resourceType: "posts")
    .include(["author", "comments", "comments.author"]) // Sideload relationships
    .whereProperty("upvotes", greaterThanOrEqualTo: 8) // Only with 8 or more upvotes
    .whereRelationship("author", isOrContains: user) // Where the author is a given user
    
query.findResources() // Execute the query
```

## Fetching related resources
Related resources can be fetched using the `findRelated` method or using a `Query`.

```swift
// Assuming 'post' is a fetched resource, fetch its author

// Using findRelated
post.findRelated("author")

// Using a query
let query = Query(resource: post, relationship: "author")
query.findResources()
```