Information of the database and the database structure will be updated here.

### Initial database diagram:
![database diagram](https://github.com/gotonode/ohtu/blob/master/docs/images/ohtu-dbdiagram.jpg)

### Initial CREATE TABLE statements: 
**(to be fine-tuned and thought through before actually put into use in the database)**

```sql
CREATE TABLE bookmark( 
    id INTEGER PRIMARY KEY, 
    title varchar(100),
    addDate Date,
    type varchar(1)
);  

CREATE TABLE blogpost (
    id integer,  
    author varchar(50),
    url varchar(100),                                                                                                           
    FOREIGN KEY (id) REFERENCES bookmark(id)); 
```