JSON:API is agnostic about filter strategies. Because of this, Spine by default only supports 'is equal to' filtering in the form of `?filter[key]=value`.

You can add a custom filter strategy by subclassing the built in `Router` class and overriding the `queryItemForFilter(filter: NSComparisonPredicate)` method. This method takes a comparison predicate and returns a matching `NSURLQueryItem`.

## Example: implementing a 'not equal to' filter
In this example, a switch statement is used to add a 'not equal filer in the form of `?filter[key]=!value`.

```swift
class CustomRouter: Router {
	override func queryItemForFilter(filter: NSComparisonPredicate) -> NSURLQueryItem {
		switch filter.predicateOperatorType {
		case .NotEqualToPredicateOperatorType:
			return NSURLQueryItem(name: "filter[\(filter.leftExpression.keyPath)]", value: "!\(filter.rightExpression.constantValue)")
		default:
			return super.queryItemForFilter(filter)
		}
	}
}

let baseURL = NSURL(string: "http://api.example.com/v1")
let spine = Spine(baseURL: baseURL, router: CustomRouter())
```