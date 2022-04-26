<!-- @format -->

# MYSQL

Is a relational database, A relational database is organized in two dimensionals tables comprised oof rows and columns

A relational databae has tables, it could have one table or many.

Tables has rows and columns.

A row is like an individual record in a table, in fact, some will use the term record interchangeably with row.
Each row in the table has a unique key. The table's uinique key may, or may not, corresponding with a column in the table. Sometimes the unique key is hidden, but the table must have one. When a column is used as the unique key, its often call the primary key. Primay just means that the column is used as the primary key for this table.

The tables keys are used to created relationships between tables. Foreign keys referes to keys from other tables. This relationships make it possible to use joined queries to thear rows in a several tables as joined units.

# SELECT ROWS

```sql
 SELECT * FROM Country ORDER BY Name;
```

You can select colums and add and allias to it with AS

```sql
SELECT Name, Continent, Region AS 'Territory', LifeExpectancy AS 'Life Expec' FROM Country ORDER BY Name;
```

Use functions COUNT(\*) , give you the numbers of rows in the table.

```sql
SELECT COUNT(*) FROM Country ORDER BY Name;
```

I can add the limit of rows its display

```sql
SELECT * FROM Country ORDER BY Name LIMIT 5;
```

```sql
SELECT * FROM Country ORDER BY Name LIMIT 7, 5; // the first 7 is the offset, it will start after the first seven rows
```

I can add a WHERE clause

```sql
SELECT COUNT(*) FROM Country WHERE Population > 100000000;

SELECT COUNT(*) FROM Country WHERE Population > 100000000 AND Continent = 'Europe';
```

# Inserting Data

Using other table

```sql
USE scratch;

SELECT * FROM Customer;  // To see the columns

INSERT INTO customer (name, address, city, state, zip) VALUES ('Fred Flinstone', '123 Colombua', 'California', 'CA','91234'); // Inter data into the table

INSERT INTO customer (name, city, state) VALUES ('Luis' , 'Sydney', 'NW'); // Can insert just a few fields

```

# Updating Data

You can select rows with WHERE clause and LIKE to specift the value of the field , the % symbol indicate any series of characters following Luis

```sql
SELECT * FROM customer WHERE name LIKE 'Luis%';

UPDATE customer SET address = '123 Music Avenue', zip ='9894' WHERE name LIKE 'Luis%';

UPDATE customer SET address = NULL, zip ='9894' WHERE name LIKE 'Luis%';

```

If you have the following error message

```js
Error Code: 1175. You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
To disable safe mode, toggle the option in Preferences -> SQL Editor and reconnect.
```

run this statement:
SET SQL_SAFE_UPDATES = 0;

# Create Table

```sql

CREATE TABLE test ( a INT, b VARCHAR(16) , c VARCHAR(16) );
INSERT INTO test VALUES ( 1, 'this', 'right there');
INSERT INTO test VALUES ( 2, 'this', 'over there');
INSERT INTO test VALUES ( 3, 'another', 'nowhere');
INSERT INTO test VALUES ( 4, 'again', 'guess where?');
INSERT INTO test VALUES ( 1, 'one more', 'everywhere!');

SELECT * FROM test;


```

# Delete Data ( rows )
