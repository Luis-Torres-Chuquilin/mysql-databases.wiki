<!-- @format -->

Welcome to the mysql-databases wiki!

# SQL statement

You can wwrite sql statements with lowercase and without semicolon if its only one statement, but in terms of consistan is better to define a way so others developers can follow your code easily

```sql
SELECT * FROM TABLE;

select * from table;
```

To write comments

```sql
SELECT * FROM TABLE;  -- this is a comment

```

Allow multi-line comment

```sql

/*
This is a multi-line comment
*/

```

It allow to use # character but its not recommend to use.

```sql

SELECT * FROM TABLE;  # not  standard SQL
```

# SQL clauses

A statement may have one or more clauses, depending on the syntax of statement.
The next statement have a FROM clause and a WHERE clause.

FROM clauses specify the table
WHERE clauses specify a condition that must be satisfied for each of the row selected

```sql
SELECT * FROM ALBUN WHERE Label = 'Columbia';

```

# SQL functions

Functions are used to perfom specific operations on data, in this example the COUNT function is used to find the number of rows matching the specific condition in the WHERE clause

```sql
SELECT COUNT(*) FROM Albun WHERE Label = 'Columbia';

```

# SQL expressions

Expression are used in SQL to derive values from data, the next satement have two expressions.

The expression divides the population columns by one million in order to display the population in millions. And this logical expression is used to select only those rows where the population column is greater than or equal to one million.

```sql
SELECT Name, Population / 1000000 AS PopMM FROM Country
    WHERE Population >= 100000
    ORDER BY Population DESC;


```
