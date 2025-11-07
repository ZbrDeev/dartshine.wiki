To receive requests and send responses, you should use a Controller. Dartshine provides a class called DartshineController with five methods: GET, POST, PUT, DELETE, and PATCH.

## Example
You can do it this way:

```dart
class MyController extends DartshineController {
    @override
    Future<Response> get(HttpRequest request){
        print(request.headers);
        
        return Response.text(status: Status.ok, body: "Hello from Dartshine!");
    }
}
```
