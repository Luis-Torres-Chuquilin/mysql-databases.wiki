<!-- @format -->

# Create table

Just lik a database contains tables. a table contains rows and column for a fgiven set of data. The table definition contains the details of a dataset. Because of this, the create table statement has a lot more options than the create database statement.

- VARCHAR is a variable length character string with a maximum 255 character size.
- And we have state and zip witch are fixed size characters string, and we can see the definitions table by using describe talble DESCRIBE test2

```sql
CREATE TABLE test2 (
id INT ,
name VARCHAR(255),
address VARCHAR(255),
city VARCHAR(255),
state CHAR(2),
zip CHAR(10) );

DESCRIBE test2;
```

ou can get a different set of details by saying :

```sql

SHOW TABLE STATUS;  -- mode information about tables
SHOW CREATE TABLE test2; -- give you the statement that has already used to created the table test2

DROP TABLE test2;
DROP TABLE IF EXISTS test2;
```

# Inserting Data

Using other table

```sql
USE scratch;

SELECT * FROM Customer;  -- To see the columns

INSERT INTO customer (name, address, city, state, zip) VALUES ('Fred Flinstone', '123 Colombua', 'California', 'CA','91234'); -- Insert data into the table

INSERT INTO customer (name, city, state) VALUES ('Luis' , 'Sydney', 'NW'); -- you are allow to insert just some / little / few fields, not all the fields

```
