## Databases
A program that store and retrieves (large mount of structured) data.<br>
user <---> web servers <---> data servers

## Tables
Link:
columns

ID | votes | user | date | title | url　　　　<---row
---|-------|------|------|-------|----
5  |207    |12    |1009  |lol    | http

## Type of Database
- relational database
(SQL)<br>
postgresql -- raddit<br>
MySQL -- Facebook<br>
SQLite --<br>
Oracle --<br>
- Google app engine's datastore
- Dynamo amazon
- NoSQL
    mongo
    couch

## SQL
Structured Query Language invented in 1970s.
```
SELECT * FROM links WHERE id = 5 ORDER BY id DESC;ASC
```
Take python as an example
```python
import sqlite3
def query():
    cursoor = db.excute("select * from links;") # make a cursor for the database
    results = cursor.fetch_all()
    for link_tuple in cursor:                   # can get a tuple of each row
        link = Link(*link_tuple)
    return results
```
## Joins
Links:

ID | votes | user | date | title | url
---|-------|------|------|-------|----
5  |207    |12    |1009  |lol    | http

User:

ID | name | passwd | date
---|-------|------|------
5  |207    |12    |1009  