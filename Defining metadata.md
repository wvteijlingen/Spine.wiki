JSONAPI supports deserialization of metadata from the server requests. Because the jsonapi spec does not define the layout of the meta section, you must configure this yourself.

## Configuring the meta
Create a subclass of the provided `Meta` subclass. You can add instance variables and override `persistentAttributes` just like in `Resource` subclass. The method `resourceType` must NOT be overridden.

You must register the meta class in the same way as a regular resource class using `registerType`.