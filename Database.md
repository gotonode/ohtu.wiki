Information of the database and the database structure will be updated here.

### Initial database diagram:
![database diagram](https://github.com/gotonode/ohtu/blob/master/docs/images/ohtu-dbdiagram.jpg)

### Initial CREATE TABLE statements: 
**(to be fine-tuned and thought through before actually put into use in the database)**

```sql
CREATE TABLE IF NOT EXISTS "Bookmark" (
    id INTEGER PRIMARY KEY,
    title varchar(200),
    addDate datetime default current_timestamp,
    type varchar(1)
);

CREATE TABLE IF NOT EXISTS "Blogpost" (
    id integer NOT NULL,
    author varchar(100),
    url varchar(400),
    FOREIGN KEY (id) REFERENCES bookmark(id)
); 
```