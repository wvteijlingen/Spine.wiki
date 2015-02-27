JSON:API is agnostic about filter strategies. Because of this, Spine by default only supports 'is equal to' filtering in the form of `?filter[key]=value`.

You can add a custom filter strategy by subclassing the build in `Router` class and overriding the `queryItemForFilter(filter: NSComparisonPredicate)` method. This method takes a comparison predicate and returns a matching `NSURLQueryItem`.

## Example: implementing a 'not equal to' filter
In this example, a switch statement is used to add a 'not equal filer in the form of `?filter[key]=!value`.

```swift
public func queryItemForFilter(filter: NSComparisonPredicate) -> NSURLQueryItem {
    switch filter.predicateOperatorType {
    case .EqualToPredicateOperatorType:
        return NSURLQueryItem(name: "filter[\(filter.leftExpression.keyPath)]", value: "\(filter.rightExpression.constantValue)")
    case .NotEqualToPredicateOperatorType:
        return NSURLQueryItem(name: "filter[\(filter.leftExpression.keyPath)]", value: "!\(filter.rightExpression.constantValue)")
    default:
        assertionFailure("Not supported")
    }
}
```