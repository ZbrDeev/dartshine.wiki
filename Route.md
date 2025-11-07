In Dartshine the route is defined by DartshineRoute and for specify yours routes you should override urls with type of List<RouteUrl>. You should pass 3 arguments, the path, the controller and the supported method. You can specify an errorHandler with your custom response.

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