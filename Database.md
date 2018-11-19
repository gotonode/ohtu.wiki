Information of the database and the database structure of the application will be updated here.

### Initial database diagram:
![database diagram](https://github.com/gotonode/ohtu/blob/master/docs/images/ohtu-dbdiagram.jpg)

### Initial CREATE TABLE statements: 

```sql
CREATE TABLE IF NOT EXISTS Bookmark (
    id INTEGER PRIMARY KEY,
    title varchar(200),
    addDate datetime default current_timestamp,
    type varchar(1)
);

CREATE TABLE IF NOT EXISTS Blogpost (
    id integer NOT NULL,
    author varchar(100),
    url varchar(400),
    PRIMARY KEY (id),
    FOREIGN KEY (id) REFERENCES Bookmark(id)
);
```

### Here is the code used in https://yuml.me to create the database diagram:
```
[Bookmark|(pk)id:Integer; title:String; addDate:Date; type:Char],
[Blogpost|(fk)bookmark_id:Bookmark; author:String; url:String]

[Bookmark]-[Blogpost]
```