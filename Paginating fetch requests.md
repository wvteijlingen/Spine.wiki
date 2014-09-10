## Paginating a single query
You can paginate a single query using the `limit` and `startAtPage` methods.

## Using the Paginator class
The paginator class provides a simple means of paginating and loading of additional pages.

You instantiate a `Paginator` by passing it a `Query` configured to fetch the resources you need.

_NOTE: If you do not use the JSONAPI singleton, you must also pass a `JSONAPI` instance._

### Requirements
Using the `Paginator` class requires that you [registered a Meta class](https://github.com/wvteijlingen/swift-json-api/wiki/Defining-metadata) that implements the `Paginatable` protocol. The paginator consults the response metadata to determine the next and previous page URLs, as well as check whether it can fetch the next or previous page.

### Fetching resources
Fetching the next or previous page can be done using the `fetchNextPage` and `fetchPreviousPage` methods. You can also jump to a specified page by setting the `currentPage` instance variable.

All fetched resources will accumulate in the `fetchedResources` array. You can use this to back a UITableView datasource for example.