## Resource classes

Every resource should have a class that implements the `ResourceProtocol` protocol. Spine comes with a `Resource` class that implements this protocol, ready for subclassing.

### Configuring the resource type
Each resource has a resource type, which is always in plural form. This type is (among other things) used to create the URL where the resource can be found in the API. A post resource could have the resource type: `posts`.

To configure the resource type, override the computed variable `resourceType`, and return the type in plural form.

### Configuring the resource fields
You need to specify the fields that must be persisted using an array of `Attribute`s. These attributes are used when turning a JSON response into resources instances and vice versa. The name of each attribute corresponds to a variable on your resource class. This variable **must** be specified as optional. By default, the key in the JSON will be the same as your attribute name. You can specify a different key by using `serializeAs(name: String)`.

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
        dynamic var canonicalURL: NSURL?
	dynamic var author: User?
	dynamic var comments: LinkedResourceCollection?

	override class var resourceType: String {
		return "posts"
	}

	override var attributes: [Attribute] {
		return attributesFromDictionary([
			"title": PropertyAttribute(),
			"body": PropertyAttribute().serializeAs("content"),
			"creationDate": DateAttribute().serializeAs("created-at"),
			"canonicalURL": URLAttribute().serializeAs("url"),
			"author": ToOneAttribute(User.resourceType),
			"comments": ToManyAttribute(Comment.resourceType)
		])
	}
}


// Register resource class
spine.registerResource(Post.resourceType) { Post() }
```