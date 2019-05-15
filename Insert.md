# Insert
## Description
`Insert` class using to insert into DB.
## Using
First, you need to create values, which will be inserted, using class `Value` in the header `value.h`:
```cpp
Value v;
v("first_name", "Andrey")("last_name", "Rublev")("age", 34);
```
After, you need to insert this values. Create `Insert` class, pass **QSqlDatabase** as the first argument, **table name** as the second argument, **your values** as the third argument: 
```cpp
Insert ins(db, "employee", v);
```
And now, you can call `prepare` method, to prepare the query and `exec` to execute the query:
```cpp
if (!ins.prepare())
    qDebug() << ins.error();
else
    if (!ins.exec())
        qDebug() << ins.error();
    else
        qDebug() << "SUCCESS!";
```
## Methods
* `prepare` - prepare the query.
* `exec` - execute the query.
* `error` - last error of query.
* `pureQuery` - return QSqlQuery by reference (non-const).
* `textQuery` - return query text.
* `good` - true if all ok, otherwise false.

## Examples 
**NOTE**: `SQL::getDatabase()` - your QSqlDatabase!

```cpp
Value v;
v("first_name", "Anton")("last_name", "Rublev")("age", 41)("city", "Moscow")
    ("post", "programmer")("salary", 156700.00);
Insert i(SQL::getDatabase(), "employee", v);
i.prepare();
i.exec();
if (!i.good()) 
   qDebug() << i.error();
```

```cpp

Value v;
v("first_name", "Anton")("last_name", "Rublev")("age", 41)("city", "Moscow")
    ("post", "programmer")("salary", 156700.00);
Insert i(SQL::getDatabase(), "employee", v);
if (!i.prepare) 
    qDebug() << i.error();
else 
    if (!i.exec())
        qDebug() << i.error();
```
