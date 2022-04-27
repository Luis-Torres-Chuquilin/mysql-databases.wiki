<!-- @format -->

# Comparison Operators

Zero is treated as false
And any nonzero values is treated as true

```sql
SELECT 0 = 1;  -- result 0
SELECT 0.0 = 0; -- result 1
SELECT '0.0' = 0; -- result 1
SELECT '0.1' = 0; -- result 0
SELECT '0.1' > 0; -- result 1
SELECT '0.1' < 0; -- result 0
SELECT 0.1 < 0; -- result 0

SELECT 9 != 7; -- result 1
SELECT 9 <= 7; -- result 0
SELECT 9 >= 7; -- result 1

SELECT (9 > 7) AND (12 < 27); -- result 1
SELECT (9 > 7) OR (12 < 27); -- result 1

SELECT (9 > 7) IS TRUE; -- result 1
SELECT (9 > 7) IS NOT TRUE; -- result 0

SELECT 1 AND 1; -- result 1 , 'cause true and true is true
SELECT 1 OR 1; -- result 1
SELECT 1 OR 0; -- result 1
SELECT 1 XOR 0; -- result 1 XOR require that one side of the operation is true and other side is false
SELECT 1 XOR 1; -- result false

SELECT 1 IS TRUE; -- result  1
SELECT 1 IS NOT TRUE; -- result  0

SELECT 1 IS NULL; -- result  0
SELECT 1 IS NOT NULL; -- result  1

SELECT 0 IS NULL; -- result  0
SELECT 0 IS NOT NULL; -- result  1


SELECT NULL IS NULL; -- result  1

SELECT '' IS NULL;  -- result 0

SELECT 7 IN (1,5,9) -- result 0
SELECT 7 IN (1,7,9) -- result 1

```

```sql
USE world;
SELECT name AS 'Country', ROUND(Population/1000000) AS 'PopPM' FRON country WHERE Population > 5000000 AND Continent IN ('Asia' , 'Europe') ORDER BY Population DESC;
```

```sql

SELECT t.title AS 'Track', t.track_number AS 'Track No', a.title AS 'Album',
    a.artist AS 'Artist', t.duration AS 'Seconds'
  FROM Album AS a
  JOIN Track AS t ON t.album_id = a.id
  WHERE t.duration > 120 AND t.track_number > 3
  ORDER BY t.duration DESC;

```
