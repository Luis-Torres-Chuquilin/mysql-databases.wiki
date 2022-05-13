<!-- @format -->

# Modify Tables

# Modift the data type of a column

```sql


CREATE TABLE customers( id INT  PRIMARY KEY, first_name VARCHAR(100), last_name VARCHAR(100), email VARCHAR(100)); -- Previous, without the auto_increment

ALTER TABLE customers
		MODIFY id INT auto_increment;

DESCRIBE customers; --  describe the table, u can see the auto_increment field
```
