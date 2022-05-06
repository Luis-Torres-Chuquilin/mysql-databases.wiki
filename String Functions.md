<!-- @format -->

# String comparisons

Get the countries where the a is the second letter of the name.

```sql

USE world;
SELECT Name FROM country WHERE Name LIKE '_a%' ORDER BY Name;

SELECT Name FROM country WHERE STRCMP(Name, 'France') <= 0 ORDER BY Name;

```

[STRCMP] compares two strings by sort value, and it returns one if the left-hand sstring sorts lower than the right, zero if is equal and plus one if the left-hand string sorts higher than the right

```sql

SELECT Name FROM country WHERE STRCMP(Name, 'France') <= 0 ORDER BY Name;

```

# Regular expression

RLIKE represents the regular expression.

[y$] returns all the countries that ends in [y].

```sql
USE world;
SELECT Name FROM country WHERE Name RLIKE 'y$' ORDER BY Name;

```

['[xz][ai]'] looks for and [xy] following by [ai]

```sql
USE world;
SELECT Name FROM country WHERE Name RLIKE '[xz][ai]' ORDER BY Name;

```

# String Concatenation

```sql
SELECT 'This ' || 'and ' || 'that';
SELECT CONCAT('This ', 'and ', 'that'); -- This and that
SELECT CONCAT('Love', ' ', 'is', ' ', 'all', ' ', 'you', ' ', 'need');
SELECT CONCAT('one', 'two'); -- onetwo
SELECT CONCAT('string', 42); -- string42
SELECT CONCAT(42, 42); -- 4242

```

# Numeric conversions

```sql

SELECT 32742; -- 32742
SELECT HEX(32742); -- 7FE6 -- dispay in base 16 HEX decimal using a combination of letters and numbers
SELECT OCT(32742); -- 77746 -- OCTAL is base eight , there is no numbers higher than number 7
SELECT BIN(32742); -- 111111110 ... --- BIN expressed in binary

SELECT CONV('32742',10,16); -- 7FE6 -- conver this from base 10 to base 16
SELECT CONV('7FE6',16,10);
SELECT CONV('28K6',24,10);
```

# Trimming and padding

```sql

USE scratch;
SELECT * FROM customer WHERE name LIKE '  Bill Smith  '; -- null
SELECT * FROM customer WHERE name LIKE TRIM('  Bill Smith  '); -- match Bill
SELECT TRIM('  Bill Smith  '); -- Bill Smith
SELECT CONCAT(':', TRIM('  Bill Smith  '), ':'); -- :Bill Smith:
SELECT CONCAT(':', RTRIM('  Bill Smith  '), ':'); -- :Bill Smith:
SELECT CONCAT(':', LTRIM('  Bill Smith  '), ':'); --- "Bill Smith   : , just trimp spaces in the left size
SELECT  TRIM('x' FROM 'xxxBill Smithxxx'); -- Bill Smith
SELECT CONCAT(':', TRIM('x' FROM 'xxxBill Smithxxx'), ':');

SELECT LPAD('Price', 20, '.');  --........Price -- its a total of 20 characters,
SELECT LPAD('Price', 20, '. ');
SELECT RPAD('Price', 20, '. ');

```

# Case convention

```sql
USE scratch;
SELECT UPPER(name) FROM customer;
SELECT LOWER(name) FROM customer;
SELECT CONCAT(UPPER(SUBSTRING(name, 1, 1)),LOWER(SUBSTRING(name, 2))) FROM customer;
```

# Substrings

```sql
SELECT SUBSTRING('this is a string', 6); -- is a string
SELECT SUBSTR('this is a string', 6); -- is a string
SELECT SUBSTR('this is a string', 6, 4);  -- is a
SELECT SUBSTR('this is a string', -6); -- string -- the last 6 characters
SELECT SUBSTR('this is a string', -6, 4);

SELECT SUBSTRING_INDEX('this is a string', ' ', 1);
SELECT SUBSTRING_INDEX('this is a string', ' ', 2);
SELECT SUBSTRING_INDEX('this is a string', ' ', -2);
```

# Soundex

```sql
SELECT SOUNDEX('bill'), SOUNDEX('bell');
SELECT SOUNDEX('acton'), SOUNDEX('action');
SELECT SOUNDEX('acting'), SOUNDEX('action');

SELECT 'bill' SOUNDS LIKE 'boil', 'bill' SOUNDS LIKE 'phil';

```

```

```
