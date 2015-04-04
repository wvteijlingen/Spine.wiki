JSON:API is agnostic about pagination strategies. Because of this, Spine by default only supports two pagination strategies:
- Page based pagination using the `page[number]` and `page[size]` parameters
- Offset based pagination using the `page[offset]` and `page[limit]` parameters

You can add a custom filter strategy by creating a new type that conforms to the `QueryPagination` protocol, and then subclassing the built in `Router` class and overriding the `queryItemsForPagination(pagination: QueryPagination)` method.

## Example: implementing 'cursor' based pagination
In this example, cursor based pagination is added a using the `page[limit]`, and either a `page[before]` or `page[after]` parameter.

```swift
public struct CursorBasedPagination: QueryPagination {
	var beforeCursor: String?
	var afterCursor: String?
	var limit: Int
}
```

```swift
class CustomRouter: Router {
	override func queryItemsForPagination(pagination: QueryPagination) -> [NSURLQueryItem] {
		if let cursorPagination = pagination as? CursorBasedPagination {
			var queryItems = [NSURLQueryItem(name: "page[limit]", value: String(cursorPagination.limit))]
			
			if let before = cursorPagination.beforeCursor {
				queryItems.append(NSURLQueryItem(name: "page[before]", value: before))
			} else if let after = cursorPagination.afterCursor {
				queryItems.append(NSURLQueryItem(name: "page[after]", value: after))
			}
			
			return queryItems
		} else {
			return super.queryItemsForPagination(pagination)
		}
	}
}

let baseURL = NSURL(string: "http://api.example.com/v1")
let spine = Spine(baseURL: baseURL, router: CustomRouter())
```