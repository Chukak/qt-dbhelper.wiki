# PureQuery
## Descriction
`PureQuery` class using to execute custom query.

## Using
Just pass query string to `PureQuery` class:
```cpp
PureQuery q(SQL::getDatabase(), "SELECT COUNT(id), AVG(salary) FROM employee")
```

And call `prepare` and `exec` methods:
```cpp
q.prepare();
q.exec();
```

## Methods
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
PureQuery q(SQL::getDatabase(), "SELECT COUNT(id), AVG(salary) FROM employee");
q.prepare();
q.exec();
q.next();
// ...
```