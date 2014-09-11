All fetch operations are asynchronous and return futures using the [BrightFutures](https://github.com/Thomvis/BrightFutures) futures library. This makes it easy to chain requests and respond to success or failure. See the `BrightFutures` documentation on how to use futures.

The returned futures contain one or multiple resources and an optional object containing metadata about the response.