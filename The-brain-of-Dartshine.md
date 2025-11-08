Dartshine needs the Server class to be run. The Server class has 3 required parameters and 2 optional parameters. Then, you should run the server with the run method in Server. You should run the server in main, and it should be asynchronous.

## Example
```dart
void run() async {
  Server server =
      Server(port: 8000, routes: Routes(), orms: Orms(), middleware: Middleware(), debug: false);

  Server(routes: Routes(), orms: Orms(), middleware: Middleware());
  await server.run();
}
```