# Select
## Description
`Select` class using get data from DB.
## Using
First, you need to create list of columns, which you want to get:
```cpp
ColumnList list;
list << "id" << "first_name" << "last_name" << "age" << "city" << "post"
     << "salary" << "date_created";
```
After, you need to create from statement using `From` class in the header `statements/from.h`:
```cpp
From f;
f << "employee";
```
If you need, add where statement using `Where` class in the header `statements/where.h`:
```cpp
Where w;
w << "age < " << 35;
```
Now, create select query using `Select` class, pass **QSqlDatabase** as the first argument, **column list** as the second argument, **from statement** as the third argument:
```cpp
Select s(SQL::getDatabase(), list, f);
s.addWhere(w); // where statement
```
**NOTE**: At the moment this method works in MySQL and PostgreSQL databases!

Also, you can choose number of rows in result. Use the `limit(int)` method:
```cpp
s.limit(5)
```

At the end, call `prepare` and `exec` methods:
```cpp
s.prepare();
s.exec();
if (!s.good())
    qDebug() << s.error();
```

## Methods
* `addWhere` - add where statement to final query.
* `limit` - returning number of rows
* `orderBy` - order result by columns.
* `next` - set iterator to next returning value.
* `value` - get value at number, similar the `QSqlQuery::value` method.
* `size` - number of returning values.
* `prepare` - prepare the query.
* `exec` - execute the query.
* `error` - last error of query.
* `pureQuery` - return QSqlQuery by reference (non-const).
* `textQuery` - return query text.
* `good` - true if all ok, otherwise false.

## Examples
**NOTE**: `SQL::getDatabase()` - your QSqlDatabase!

```cpp
ColumnList list;
list << "first_name" << "last_name" << "age" << "city" << "post"
     << "salary" << "date_created" << "has";

From f;
f << "employee JOIN has_privileges ON employee.id = has_privileges.id_emp";

Select s(SQL::getDatabase(), list, f);
s.limit(3);
s.prepare();
s.exec();
while (s.next()) {
    qDebug() << "first name is " << s.value(0).toString();
    // ....
}
```

```cpp
ColumnList list;
list << "id" << "first_name" << "last_name" << "age" << "city" << "post"
     << "salary" << "date_created";

From f;
f << "employee";

Where w;
w << "age < " << 35;

Select s(SQL::getDatabase(), list, f);
s.addWhere(w);
s.prepare();
s.exec();
if (s.good()) {
    while(s.next()) {
        // ... values
    }
}
    
```