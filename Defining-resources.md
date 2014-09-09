# Resource classes

Every resource should have a class, subclassed from `Resource`. This class should override the public variables `resourceType` and `persistentAttributes`.

## Attributes to override
attribute | explanation
----|------|----
resourceType | The `resourceType` should return the type of resource in plural form. A post resource could have the resource type: `posts` for example. This type is (among other things) used to create the URL where the resource can be found in the API.
persistentAttributes | The `persistentAttributes` should return an array of attributes that must be persisted. Attributes that are not in this array are ignored when fetching and saving.

### Configuring the resource type
Each resource is associated with one resource type, which is always in plural form. This type is (among other things) used to create the URL where the resource can be found in the API. A post resource could have the resource type: `posts`.

To configure the resource type, override the computed variable `resourceType`, and return the type in plural form.

### Configuring the resource attributes
You need to specify the attributes that must be persisted using an array of `ResourceAttribute` structs. These attributes are used when turning a JSON response into Resource instances and vice versa. The name of each attribute corresponds to a variable on your resource class. This variable **must** be specified as optional. By default, the key in the JSON will be the same as your attribute name. You can specify a different key by using `ResourceAttribute(type: representationName:)`.

### Attribute types
type | usage
-----|------
Property | A regular attribute that can be serialized by NSJSONSerialization. E.g. a String or NSNumber.
Date     | A NSDate attribute. These will be serialized and deserialized using ISO 8601.
ToOne    | A to-one relationship to another resource.
ToMany   | A to-many relationship to other resources.

## Example
```
class Post: Resource {
	var title: String?
	var body: String?
	var author: User?
	override var resourceType: String {
		return "posts"
	}
	override var persistentAttributes: [String: ResourceAttribute] {
		return ["title": ResourceAttribute(type: .Property),
		        "body": ResourceAttribute(type: .Property, representationName: "content"),
		        "author": ResourceAttribute(type: .ToOne)]
	}
}
```