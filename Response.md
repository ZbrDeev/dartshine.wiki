Dartshine provides you with a Response class. You can send 6 types of data (HTML, JSON, text, status, redirect, and custom data). You should provide a valid status for each type of data (except for redirect), valid data for HTML, JSON, text, and custom data, and the headers can be null.

## Example 

```dart
// For sending HTML:
Response.html(status: Status.ok, body: Template(path: "path/to/html").render(), headers: {"token": "my_token"});

// For sending JSON:
Response.json(status: Status.ok, data: {"username": "john_doe"});

//For sending text:
Response.text(status: Status.ok, body: "A message from Dartshine");

// For sending status:
Response.status(status: Status.created);

// For sending redirect:
Response.redirect("/this/path");

// For sending custom data:
Response(status: Status.accepted, body: "Data goes here", headers: {}, dataType: "text/plain");