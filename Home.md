Welcome to the swift-json-api wiki!

## Requirements and caveats
* Top level link templates only support interpolation using the resource ID, or the IDs of the related resources.
* Links **must** include a `type`. Either in the resource itself or in a top level link template.
* For sideloading to work, the server **must** support the `include` query parameter.
* Relationship URLs of the type `<resource-name>/<resource-id>/links/<relationship-name>` are not supported.
* The jsonapi `sort[TYPE]` sorting type is not supported.
* Patch operations are not supported. Saving uses POST or PUT.
* Primary resources in the server responses **must** be keyed by their resource type in plural form.
* The server **must** support client generated IDs.
* Updating relationships will always use a PUT request and thus replacing the complete set of data. Individual adding a removing of relationships is not supported.

## Getting started
* [Implementing and configuring the JSONAPI library](https://github.com/wvteijlingen/swift-json-api/wiki/Implementation-and-configuration)
* [Defining resources](https://github.com/wvteijlingen/swift-json-api/wiki/Defining-resources)
* [Defining metadata](https://github.com/wvteijlingen/swift-json-api/wiki/Defining-metadata)

## Using swift-json-api
* [Fetching resources](https://github.com/wvteijlingen/swift-json-api/wiki/Fetching-resources)
* [Saving and deleting resources](https://github.com/wvteijlingen/swift-json-api/wiki/Saving-and-deleting-resources)
* [Paginating fetch requests](https://github.com/wvteijlingen/swift-json-api/wiki/Paginating-fetch-requests)

## Advanced
* Using a custom HTTP client
* [Understanding the Serializer](https://github.com/wvteijlingen/swift-json-api/wiki/The-serializer)