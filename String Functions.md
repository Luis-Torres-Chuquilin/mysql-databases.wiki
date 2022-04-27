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
