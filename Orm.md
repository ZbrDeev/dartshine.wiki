Dartshine provides you with a complete ORM with SQLite and PostgreSQL support. The supported fields are: ForeignKeyOrmField, IntegerOrmField, FloatOrmField, CharOrmField, TextOrmField, BooleanOrmField, DateTimeOrmField, and DateOrmField.

## Orm
You can create a table using the Orm class. To do this, you should create a variable of the Orm type, then specify the table name and fields.

```dart
Orm users = Orm(tableName: 'users', fields: [
  CharOrmField(fieldName: 'username', unique: true, nullable: false),
  CharOrmField(fieldName: 'name', nullable: false),
  TextOrmField(fieldName: 'email', unique: true, nullable: false),
  CharOrmField(fieldName: 'password', nullable: false),
  TextOrmField(fieldName: 'bio'),
  DateTimeOrmField(fieldName: 'created_at', autoNow: true),
  TextOrmField(fieldName: 'avatar'),
  TextOrmField(fieldName: 'banner'),
]);
```

## DartshineOrm 
To create an ORM, you should first create a class that extends DartshineOrm and configure which database you want to use along with the necessary information.

### SQLite
```dart
class Orms extends DartshineOrm {
  @override
  DbType get type => DbType.sqlite;

  @override
  String get name => 'mydatabase.db';

  @override
  List<Orm> get orms => [users];
}
```

### PostgreSQL
```dart
class Test extends DartshineOrm {
  @override
  DbType get type => DbType.postgresql;

  @override
  String get host => 'localhost';

  @override
  String get database => 'my_db';

  @override
  String get username => 'username';

  @override
  String get password => 'mypassword';

  @override
  int get port => 5432;

  @override
  List<Orm> get orms => [users];
}
```

## SQL Command
There are 4 major commands: Get, Insert, Delete, and Update.
REMARK: All methods are asynchronous.

### Get
After you call the `get()` method, you should call either `all` or `column` method, then you can use clauses like `where`, `orderBy`, and `pagination`. After doing that, you can call three major results: `count`, `fetchOne`, and `fetchAll`.

```dart
await users.get().all().where(query: "id = ?", data: [id]).fetchAll();
```

### Insert
After you call the `insert()` method, you should add the value with the `value` method. Then, if you want to return some value, you can call the `returning` method. After doing that, you can call three main methods: `execute`, `fetchOne`, and `fetchAll`.

```dart
await users.insert()
.value("username", "john_doe")
.value("name", "John Doe")
.value("email", "john@test.com")
.value("password", "password")
.value("age", 32)
.returning(["id"]).fetchOne();
```

### Delete
After you call the `delete()` method, you can call the `where` method and `returning` a value if you want to receive some value after deleting. After doing that, you can call three main methods: `execute`, `fetchOne`, and `fetchAll`.

```dart
await users.delete().where(query: "username = ?", data: ["john_doe"]).execute();
```

### Update
After you call the `update()` method, you should set the value using the `set` method. After that, you can use the `where`, `orderBy`, and `returning` methods. Once you have done that, you can call the three main methods: `execute`, `fetchOne`, and `fetchAll`.

```dart
await users.update()
.set("name", "Johnny Doe")
.set("age", 27)
.execute();
```

## SQL clause
This section defines how to use each SQL clause.

### Count
Count is used to count how many data entries are in the table. You should specify a column, and if you want, you can set the distinct option to true.

```dart
await users.get().count(column: "*", distinct: true); // All is defined with '*'
await users.get().count(column: "id");
await users.get().where(query: "id = ?", data: [id]).count(column: "*");
```

### Execute
You can execute SQL statements without receiving the results.

```dart
await users.insert().value("username", "john").execute();
```

### FetchOne
With this method, you can receive only the first result.

```dart
Map<String, dynamic> result = await users.get().all().fetchOne();
```

### FetchAll
With this method, you can receive all results.

```dart
List<Map<String, dynamic>> results = await users.get().all().fetchAll();
```

### Where
To use this, you should pass a SQL query along with optional data parameters. The query should be in SQL format. Replace all dynamic data with '?' and pass the dynamic values into the data parameter.

```dart
await users.get().all().where(query: "id = ? AND username = ?", data: [user.id, user.username]).fetchOne();
```

### OrderBy
You should use `orderBy` with the same SQL syntax as `where`.

```dart
await users.get().all().orderBy("id DESC").fetchAll();
```

### Returning
If you want to return some values after running the command, you should use the `returning` clause and specify the columns that you want to return.

```dart
await users
 .insert()
 .value("username", form.values["username"]!)
 .returning(["id", "username", "age"]).fetchOne();
```

### All and Column
You can specify which column you want to get: `all` if you want all columns, or `column` if you want a specific column.

```dart
await users.get().all().fetchOne();
await users.get().column(["id", "age", "username"]).fetchOne();
```

### Pagination
If you want to use pagination, you can call the `pagination` method and specify the limit and the offset.

```dart
await users.get().all().pagination(limit: 10).fetchAll();
await users.get().all().pagination(limit: 10, offset: 20).fetchAll();
```