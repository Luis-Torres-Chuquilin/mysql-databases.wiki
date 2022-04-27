<!-- @format -->

```sql
SELECT 5 + 3; -- 8
SELECT 5 - 3; -- 2
SELECT 5 * 3; --- 115
SELECT 5 / 3; -- 1.66..
SELECT 5 DIV 3; -- 1
SELECT 5 MOD 3; --  2
SELECT 5 % 3; --  2 % is specific to MYSQL not SQL
SELECT 5 / 0; -- Null

```

# Operator precedence

Order of execution

```sql
SELECT 5 + 6 * 7 - 8; --
SELECT (5 + 6) * (7 - 8); --
SELECT 5 + (6 * 7) - 8; --
```

## PEDMAS

This is the common order in both mathematics and computers

- Parentheses
- Exponents
- Division
- Multiplication
- Addition
  -- Substraction

# The Case Statement

```sql

USE scratch;

DROP TABLE IF EXISTS booltest;
CREATE TABLE booltest (a INTEGER, b INTEGER);
INSERT INTO booltest VALUES (1, 0);
SELECT * FROM booltest;

SELECT
  CASE WHEN a < 5 THEN 'true' ELSE 'false' END AS boolA,
  CASE WHEN b > 0 THEN 'true' ELSE 'false' END AS boolB
  FROM booltest
;

--  The next statement has the same result
SELECT
  CASE a WHEN 1 THEN 'true' ELSE 'false' END AS boolA,
  CASE b WHEN 1 THEN 'true' ELSE 'false' END AS boolB
  FROM booltest
;

DROP TABLE IF EXISTS booltest;

```

# The IF condition

It accept three parameters, or three expressions, the first is the condition, then the result if its true and following by the result if is false.

```sql
USE scratch;

DROP TABLE IF EXISTS booltest;
CREATE TABLE booltest (a INTEGER, b INTEGER);
INSERT INTO booltest VALUES (1, 0);
SELECT * FROM booltest;

SELECT IF(a < 5, 'TRUE', 'FALSE') FROM booltest;
SELECT IF(b > 0, 'TRUE', 'FALSE') FROM booltest;

DROP TABLE IF EXISTS booltest;

```

The if statement is much simpler than the case statement for the same result
