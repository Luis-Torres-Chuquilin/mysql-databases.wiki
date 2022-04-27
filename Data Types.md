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
