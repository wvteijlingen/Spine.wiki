The Serializer is where the heavy lifting of JSONAPI is done. It is responsible for serializing and deserialing resources to and from their JSON representations.

Internally, it uses two classes for serializing and deserializing: `SerializeOperation` and `DeserializeOperation` respectively. The process in these operations is loosely modelled after the excellent Ember Data library.

## Serializing
Serializing is the process of turning the Resource instances into a JSON representation according to the jsonapi.org standard. It does this via a layered process. The serializer loops through all the resources that need to be serialized and performs the following actions:

1. It creates a dictionary to hold the serialized data for the resource.
2. It adds the resource ID to this dictionary using `addID`.
3. It adds other attributes to this dictionary using `addAttributes`.
4. It adds relationships to this dictionary using `addRelationships`.
5. It adds the serialized resource to the complete JSON dictionary, under the correct resource type.

The methods `addID`, `addAttributes` and `addRelationships` can be overridden for custom behavior. However, in most cases it is better to override the more fine grained `addAttribute`, `addToOneRelationship` and `addToManyRelationship` methods.

## Deserializing
