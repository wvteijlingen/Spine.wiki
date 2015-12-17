## Resource classes

Every resource is mapped to a class that inherits from `Resource`.

### Configuring the resource type
Each resource has a resource type, which is always in plural form. This type is (among other things) used to create the URL where the resource can be found in the API. A post resource could have the resource type: `posts`.

To configure the resource type, override the computed variable `resourceType`, and return the type in plural form.

### Configuring the resource fields
You need to specify the fields that must be persisted using an array of `Field`s. These fields are used when turning JSON into resources instances and vice versa. The name of each field corresponds to a variable on your resource class. This variable **must** be specified as optional. By default, the key in the JSON will be the same as your attribute name. You can specify a different key by using `serializeAs(name: String)`.

See [[Field types|Field-types]] for a list of built in field types.

## Registering resources
Each class must be registered using a factory method. This is done using the `registerResource` method.

## Example
```swift
// Resource class
class Post: Resource {
    dynamic var title: String?
    dynamic var body: String?
    dynamic var creationDate: NSDate?
    dynamic var author: User?
    dynamic var comments: LinkedResourceCollection?

    override class var resourceType: String {
        return "posts"
    }

    override class var fields: [Field] {
        return fieldsFromDictionary([
            "title": Attribute(),
            "body": Attribute().serializeAs("content"),
            "creationDate": DateAttribute().serializeAs("created-at"),
            "author": ToOneRelationship(User.resourceType),
            "comments": ToManyRelationship(Comment.resourceType)
        ])
    }
}

// Register resource class
spine.registerResource(Post.resourceType) { Post() }
```