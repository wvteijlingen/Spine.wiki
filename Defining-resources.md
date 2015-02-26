## Resource classes

Every resource should have a class that implements the `ResourceProtocol` protocol. Spine comes with a `Resource` class that implements this protocol, ready for subclassing.

### Configuring the resource type
Each resource has a resource type, which is always in plural form. This type is (among other things) used to create the URL where the resource can be found in the API. A post resource could have the resource type: `posts`.

To configure the resource type, override the computed variable `resourceType`, and return the type in plural form.

### Configuring the resource attributes
You need to specify the attributes that must be persisted using an array of `Attribute`s. These attributes are used when turning a JSON response into resources instances and vice versa. The name of each attribute corresponds to a variable on your resource class. This variable **must** be specified as optional. By default, the key in the JSON will be the same as your attribute name. You can specify a different key by using `serializeAs(name: String)`.

#### Attribute classes
class | usage
------|------
PropertyAttribute | A regular attribute that can be serialized by NSJSONSerialization. E.g. a String or NSNumber.
URLAttribute | An NSURL attribute. Optional baseURL can be given in its constructor.
DateAttribute | An NSDate attribute. These default to ISO 8601, but a different format can be given in its constructor.
ToOneAttribute | A to-one relationship to another resource. The linked type must be given in its constructor.
ToManyAttribute | A to-many relationship to other resources. The linked type must be given in its constructor.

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