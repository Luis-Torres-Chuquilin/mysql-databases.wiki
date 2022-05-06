<!-- @format -->

# string concatenation

```sql
SELECT 'string1' || 'string2'; -- standard not mysql
SELECT TRUE || FALSE;          -- non-standard mysql
SELECT TRUE OR FALSE;
SELECT CONCAT('string1', 'string2');

```

# quote marks

```sql
SELECT 'this is a string';
SELECT "this is a string";

USE scratch;
SELECT "name", "address" FROM customer;
SELECT `name`, `address` FROM customer;  -- non-standard operator

```

# The modulo operator

```sql
SELECT 47 / 3;
SELECT DIV(47,3);       -- standard not mysql
SELECT MOD(47,3);
SELECT 47 MOD 3;        -- non-standard operator
SELECT 47 % 3;          -- non-standard operator

```

# comments

```sql
--SQL standard comment
-- SQL standard comment

# non-standard MySQL comment
#non-standard MySQL comment

/*
    SQL standard
    multi-line comment
*/

/*!
    SELECT 'MySQL executable comment' AS `Say what?!`
*/ ;

SELECT 1 /*! + 2 */ ;

```
