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
