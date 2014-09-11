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
Deserializing is the process of turning a JSON document into the Resource instances. It does this via a layered process that closely matches that of the serializing process. The deserializer loops through all the JSON dictionaries that need to be deserialized and performs the following actions:

1. It finds and instantiates the correct class into which to deserialize the JSON.
2. It extracts the resource ID using `extractID`.
2. It extracts the resource href using `extractHref`.
3. It extracts other attributes using `extractAttributes`.
4. It extracts relationships using `extractRelationships`.

After all the resources have been extracted, the following actions are performed:

5. It resolves all the relationships using `resolveRelations`.
6. It extracts and applies the top level links section using `extractLinks`.
7. It extracts the top level meta section using `extractMeta`.

The methods `extractID `, `extractHref `, `extractAttributes `, `extractRelationships`, `extractLinks` and `extractMeta` can be overridden for custom behavior. However, in most cases it is better to override the more fine grained `extractAttribute`, `extractToOneRelationship` and `extractToManyRelationship` methods.

## Class map
Both `SerializeOperation` and `DeserializeOperation` use a `ResourceClassMap` to map resource types to `Resource` classes. The map is managed by the overarching `Serializer` class.