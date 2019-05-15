# Update
## Description
`Update` class using to update data in DB.
## Using
First, you need to create values, which will be updated, using class `Value` in the header `value.h`:
```cpp
// data in DB: first_name = "Andrey", last_name = "Rublev", age = 45, salary = 75000
// We want to update age and salary columns
Value v;
v("age", 46)("salary", 830000);
```
After, you need to update this values. Create `Update` class, similar as `Insert` class: 
```cpp
Update upd(db, "employee", v);
```

Now, you need to add where statement using class `Where` in the header `statements/where.h`:
```cpp
Where w;
w << "first_name = 'Andrey' AND last_name = 'Rublev'";

upd.addWhere(w);
```
**Note**: where statement is not important

And now, you can call `prepare` and `exec` methods:
```cpp
upd.prepare();
upd.exec();
if (!upd.good())
    qDebug() << upd.error();
```
## Methods
`addWhere` - add where statement to final query.
`prepare` - prepare the query.
`exec` - execute the query.
`error` - last error of query.
`pureQuery` - return QSqlQuery by reference (non-const).
`textQuery` - return query text.
`good` - true if all ok, otherwise false.

## Examples 
**NOTE**: `SQL::getDatabase()` - your QSqlDatabase!

```cpp
Value v;
v("age", 41)("city", "Moscow")("post", "programmer")("salary", 156700.00);

Where w;
w << "first_name = 'Anton' AND last_name = 'Rublev'";
Update u(SQL::getDatabase(), "employee", v);
u.addWhere(w);
u.prepare();
u.exec();
if (!u.good()) 
   qDebug() << u.error();
```

```cpp
#include <querytype.h>
// code ...
QDateTime dt = QDateTime::fromString("2010-04-17 16:30", "yyyy-MM-dd hh:mm");

Value v;
v("date_created", Timestamp(dt));
Update u(SQL::getDatabase(), "employee", v);
if (!u.prepare) 
    qDebug() << u.error();
else 
    if (!u.exec())
        qDebug() << u.error();
```
