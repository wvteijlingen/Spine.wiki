## Saving resources
A resource can be saved by calling the `saveInBackground` function on a resource instance.

Extra care MUST be taken regarding related resources. Saving does not automatically save any related resources. You must explicitly save these yourself beforehand. Related resources that are not saved beforehand will not be linked when saving the parent resource.

## Deleting resources
A resource can be deleted by calling the `deleteInBackground` function on a resource instance. Deleting does not cascade on the client.