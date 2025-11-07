In Dartshine, the route is defined by DartshineRoute, and to specify your routes, you should override the urls variable with a List type. You need to pass three arguments: the path, the controller, and the supported method. You can also specify an error handler with your custom response.

## Example

```dart
Response notFound(HttpRequest request){
    return Response.text(status: Status.notFound, body: "The page you are looking for does not exist.");
}

class Routes extends DartshineRoute {
  @override
  Map<Status, ErrorHandler> errorHandlers get errorHandlers => {
      Status.notFound: notFound
  }
  
  @override
  List<RouteUrl> get urls => [
        RouteUrl(path: "/", controller: RootController(), method: [Method.get])
      ];
}
```