## Built in field types
Spine comes out of the box with a few field types:

### PropertyAttribute
A property attribute is a regular attribute that can be serialized by NSJSONSerialization. E.g. a String or NSNumber.

### URLAttribute
An url attribute corresponds to an NSURL variable. These are represented by strings in the JSON document. You can instantiate it with a baseURL, in which case Spine will expand relative URLs from the JSON relative to the given baseURL. Absolute URLs will be left as is.

### DateAttribute
A date attribute corresponds to an NSDate variable. By default, these are represented by ISO 8601 strings in the JSON document. You can instantiate it with a custom format, in which case that format will be used when serializing and deserializing that particular attribute.

### ToOneRelationship
A to-one relationship corresponds to another resource. You must instantiate it with the type of the linked resource.

### ToManyRelationship
A to-many relationship corresponds to a collection of other resources. You must instantiate it with the type of the linked resources. If the linked types are not homogenous, they must share a common ancestor as the linked type.

To many relationships are mapped to LinkedResourceCollection objects.

## Custom field types
Custom field types can be created by subclassing `Attribute`. A custom attribute type must have a registered transformer that handles serialization and deserialization.

Transformers are registered using the `registerTransformer` method. A transformer is a class or struct that implements the `Transformer` protocol.

### Example: Roman Numeral field
```swift
public class RomanNumeralAttribute: Attribute { }

struct RomanNumeralTransformer: Transformer {
	func deserialize(value: String, attribute: RomanNumeralAttribute) -> AnyObject {
		let integerRepresentation: NSNumber = // Magic...
		return integerRepresentation
	}
	
	func serialize(value: NSNumber, attribute: RomanNumeralAttribute) -> AnyObject {
		let romanRepresentation: String = // Magic...
		return romanRepresentation
	}
}

spine.registerTransformer(RomanNumeralTransformer())
```