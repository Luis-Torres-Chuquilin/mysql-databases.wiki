<!-- @format -->

# Date and time types

It makesit very convenient for sosrting and searching.
Different countries and different locales have different localized formats for dates and times, some with the year to the left, some with the year to the right, some in odd, mixed up orders like month-day-year- format common in the US.

```sql
USE scratch;
SELECT NOW(); -- '2022-04-27 15:27:16' , answer in SQL FORMAT - first the year , then month ,then day , then hour, then minute, then seconds

```

DISPLAY TIMEZONE

```sql
SHOW VARIABLES LIKE '%time_zone'

SET time_zone ='+00:00'; -- this will set your timezone to UTC or GMT
SELECT NOW(); -- '2022-04-27 05:37:00'
SET time_zone = 'SYSTEM' -- get your time zone back
SELECT UTC_TIMESTAMP();  -- get the Universal Coordinated Time timestamp
```

```sql
CREATE TABLE temp ( id INT UNSIGNED UNIQUE AUTO_INCREMENT PRIMARY KEY,
stamp TIMESTAMP , name VARCHAR(64))

INSERT INTO temp (name) VALUES ('this');
INSERT INTO temp (name) VALUES ('that');
INSERT INTO temp (name) VALUES ('other');

-- modifing
DROP TABLE IF EXISTS temp;
CREATE TABLE temp ( id INT UNSIGNED UNIQUE AUTO_INCREMENT PRIMARY KEY,
stamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP, name VARCHAR(64));

INSERT INTO temp (name) VALUES ('this');
INSERT INTO temp (name) VALUES ('that');
INSERT INTO temp (name) VALUES ('other');
```
