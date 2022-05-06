<!-- @format -->

# SQL Data Types

4 types of data types

- Numeric
- String
- Date and Time
- Specialty (Boolean, enumerations and sets)

- Integer types, comes in various sizes. They have a fixed number of digits, and they have not fractional part
- Fixed point types, are used to represent precise values. 3.47 , 1000.047 , they have fixed decimal point so their scale is known. are commonly used in finantial or other applications where accuracy is more important than the ability to represent very large or very small values.
- Floating point types are used to represent real numbers. numbers with a fractional part , that may be very large or very small. 3.47 , 100.47e12

- Fixed length strings, '90210', 'SW1A 2AA' , use for .. like postal codes or form labels. They are padded with spaces for storage and trailing spaces are stripped when the strings are retieved.

- Variable length strings - are use where you can not predict the exact length of strings, but you want to conserver storage space. 'Subterranean Homesick Blues' , 'Leopar-Skin Pill-Box Hat'. Trailling spaces are not stripped

- Binary String - are available in both fixed and variable lenght varieties. BINARY(8) , VARBINARY(8). They are not treated as text adn ahve no character set and collation is according to binary value. Fixedn length binary strings are padded with zeros.

- Large object storage - Large object storages provide in both binary and text varieties. BLOB stands for binary large object. It's tipicaly used for storing images, audio and other binary media. TYBLO MEDIUMBLO LONGLBO RINTT TEST DAS DASD3FDSA

- Date and time types - are provided for storing temporal values. They're stored in standard SQL format to support efficient and sorting and searching. Time zone support is also available  
  DATE DATETIME TIMESTAMP - 2019-05-05 14:19:47.54356
  TIMESTAMP - 1970-01-01 to 2039-01-19 - Be aware that the timestam type store dates as a 32-bit epoch and is limited to dates before 19th of January, the year 2038.
  DATETIME - 1000-01-01 to 9999-12-31 - type stores rdates as a four-digit year and supporst dates up to year 9999.

- Enumerations: enumerations and sets are specially types that operate from list of strings, the enumartion type proides a single value from a list of possible values. The set type provides a set of several values form a list. Enumartions are stored as a small integer representing a position in a list. Sets are stored as bitmaps where each bit represent a position in a list.
  ENUM - single value from list , SET - several values from list.

# Storage Limits

MYSQL imposes hard limits on the number of columns per table and number of bytes per row. A table may have up to 4,096 columns and a row may be up to 65,535 bytes. This means that the maximun size of all the columns in a table must not exceed 65,535 bytes, including metadata. This inlcude the length bytes of variable length strings.
The maximum allowable size of variable byte size character sets, like UTF-8, and any other overhead permitteed by the various data types used in your column definitions.
BLOB and TEXT columns count as nine to 12 bytes each as they store their data separately.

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

<!-- @format -->

<!-- @format -->

# Integer types

INT is INTEGER

# DECIMAL type

DECIMAL(p , s) - it takes two parameters

- p Precision , the numbeer od digits that will be stored, tihs include the digits after the decimal point.
- s Scale , the position of the decimal point, Zero menas no decimal point

For example this declaration, NUMERIC is an alias for DECIMAL, and does exactly the same thing.

```sql
DECIMAL(9,2)
OR
NUMERIC(9,2)
1234567.89
DECIMAL(10,0)
1234567890
```

# Floating point types

MYSQL provides two foalting point types:

- FLOAT type is a standart IEEE 32-bit floating - REAL types is an alias for FLOAT
- DOUBLE type is a standart IEEE 64-bit they are capable of representing large and very small values, but in order to do so in a reasanoble amount of space, they sacrifice precision. It's importand to understan these limitations, as they can have signifcant effect on calculations.

KEEP IN MIND YOU SHOYLD USE FIXED POINT DECIMAL TYPE FOR FINANCIAL APPLICATIONS, PRIORITAZING PRECISION , INSTEAD OF FLOAT TYPE WHICH PRIORITIZE ACCURACITY.

```sql

SELECT da + db = 0.3 , fa + fb = 0.3 FROM numerics;  -- da + db = 0.3 its true so the response is 1 , fa + fb is not 0.3 , the response is 0
```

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

<!-- @format -->

# String types

MYSQL provides string types fpr a variety of purposes.

Character strings are used to store:

- text-based strings.
- Binary strings, store non-text-based data.
- Fixed length strinfs are padded and always use the name amount of storage.
- Variable length string use less storage.
- Large objects storage is used for storing documents and media files and other large objects.

Character strings

Character strings come in two varieties:

# CHAR(length)

- CHAR string its a fixed-length string. The paremeter is used to define the length of the string.
  [CHAR(5)] -- string lengh of five characters, it you put few than five characters in the string, it will add spaces at the end of the string in order to pad it out to five characters. When you retrieve the string from a table, any padded spaces are removed first.

```sql
CHAR(5)
```

# VARCHAR(length)

- VARCHAR string is a variable length.
  The paremeter is used to limit the length of the string. If you specift a lenth of 25 [VARCHAR(25)] , the string will have up to 25 characters, plus the one or two byte length value.
  If you put 10 characters in the string. It will use 11 bytes of storage. So in practical terms,

you'll usually use the fixed-lenh [CHAR] strings for items of predictable size, like postal codes, or fixed size abbreviations.

[VARCHAR] for vriable lenth strings, with a reasanoble maximum size, like names, titles, and moderate sized units of writting.

# BYNARY strings

Binary strins work exactly like character strings, exept they have not character set, and they use binary collation. The BINARY type works just like the CHAR type, except that instead of space characters, a binary column is padded with zeroes, and just like the CHAR type those zeroes are stripped when the data is read from the table.

VARBINARY works just like VARCHAR, but with no character set and binary collation.

# Large object storage

Large object storage is stored separetely form the table row. So the size of these columns does not count agains the hard limit on the size of a row.

BLOB objecs are binary large objects. Like BINARY sttrings they don't have a character set and they use binary collation.

TEXT objects are just like BLOBs, but they do use a character set and collation.

TINTBLOB, TINYTEXT
BLOB, TEXT
MEDIUMBLOB, MEDIUMTEXT
LONGBLOB, LONGTEXT

<!-- @format -->

# Enumeratio types

Two uniques types of work from list of strings.

## ENUM

Te enum type stroes one value from a list of possible values. It store the position rather than the string itself. So when I insert 'Pablo' it actually just inserts a one into the column, and 'Henri' is two and 'Jackson' is three. So when I retrieve it, this one, two and three also says Pablo, Henri and Jackson

```sql
DROP TABLE IF EXISTS test;

CREATE TABLE test (
  id INT UNSIGNED UNIQUE AUTO_INCREMENT PRIMART KEY,
  a ENUM('Pablo' , 'Henri', 'Jackson')
);

INSERT INTO test ( a) VALUES ( 'Pablo');
INSERT INTO test ( a ) VALUES ( 'Henri');
INSERT INTO test ( a ) VALUES ('Jackson');
INSERT INTO test ( a ) VALUES ('1');
INSERT INTO test ( a ) VALUES ('2'); -- save the value in position 2 - Henri
INSERT INTO test ( a ) VALUES ('3'); -- save the value in position 3 - Jackson

SELECT * FROM test;

```

## SET

```sql
DROP TABLE IF EXISTS test;
CREATE TABLE test (
  id INT UNSIGNED UNIQUE AUTO_INCREMENT PRIMARY KEY,
  a SET( 'Pablo', 'Henri', 'Jackson' )
);
INSERT INTO test ( a ) VALUES ( 'Pablo' );
INSERT INTO test ( a ) VALUES ( 'Henri' );
INSERT INTO test ( a ) VALUES ( 'Jackson' );
INSERT INTO test ( a ) VALUES ( 'Pablo,Jackson,Henri,Henri,Henri' );
INSERT INTO test ( a ) VALUES ( 1 );
INSERT INTO test ( a ) VALUES ( 2 );
INSERT INTO test ( a ) VALUES ( 3 );
INSERT INTO test ( a ) VALUES ( 4 );
INSERT INTO test ( a ) VALUES ( 5 );
INSERT INTO test ( a ) VALUES ( 6 );
INSERT INTO test ( a ) VALUES ( 7 );
SELECT * FROM test;

DROP TABLE IF EXISTS test;

```

<!-- @format -->

# Serial type

id INT UNSIGNED UNIQUE AUTO_INCREMENT PRIMARY KEY, can be replaced with the alias SERIAL

```sql
CREATE TABLE test (
  id INT UNSIGNED UNIQUE AUTO_INCREMENT PRIMARY KEY,
  a VARCHAR(32)
);

-- is equal to
CREATE TABLE test (
  id SERIAL,
  a VARCHAR(32)
);

SHOW CREATE TABLE test; -- To look at what is created

-- is equalt to
CREATE TABLE `test` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `a` varchar(32) DEFAULT NULL,
  UNIQUE KEY `id` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

```

In the second I craete table with id [SERIAL], and [SERIAL] is getting expanded out to all of this `id` bigint unsigned NOT NULL AUTO_INCREMENT,

Then the SERIAL alias is a convenience. The downside is taht the id is now a BIGINT which tales up more space than an INT. If you tables expect to be less than four billion rows, it maybe considered wasted space, or that may or may not matter in your application.
