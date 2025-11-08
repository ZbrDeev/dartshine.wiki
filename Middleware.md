Dartshine provides you with middleware that includes some built-in middleware (CORS, CSRF, and compression).

## Example
```dart
Future<Response> logger(HttpRequest request, MiddlewareNextFunction next) async {
  print("Request: ${request.method}");

  print("Before response");
  Future<Response> response = next(request);
  print("After response");

  return response;
}

class Middleware extends DartshineMiddleware {
  @override
  List<ResponseFunction> get middlewares => [
        logger
      ];
}
```

## Custom middleware function
To create a custom middleware function, you should follow this function definition:

```dart
Future<Response> logger(HttpRequest request, MiddlewareNextFunction next) async {
  Future<Response> response = next(request);

  return response;
}

Future<Response> sendResponse(HttpRequest request, MiddlewareNextFunction next) async {
  return Response.status(status: Status.forbidden);
}
```
The return type is Future<Response> and you should return a Response that can be your custom response (if there is an error) or the next function. There is only 2 parameters, HttpRequest and MiddlewareNextFunction. The function should be asynchrone.

The return type is `Future<Response>`, and you should return a `Response`, which can be your custom response (if there is an error or something else) or the next function. There are only 2 parameters: `HttpRequest` and `MiddlewareNextFunction`. The function should be asynchronous.

### Built-in middleware
Each built-in middleware needs a specific space in the middlewares array:

- **DartshineCsrf** should be placed at the end of the array.
- **DartshineCore** should be placed at the end of the array.
- **compress** should be placed at the start of the array.

### Example
```dart
class Middleware extends DartshineMiddleware {
  @override
  List<ResponseFunction> get middlewares => [
        compress,
        logger,
        DartshineCors(allowOrigin: "http://localhost:7000").handleCors,
        DartshineCsrf(secretKey: "my_secret_key").handleCsrf
      ];
}
```