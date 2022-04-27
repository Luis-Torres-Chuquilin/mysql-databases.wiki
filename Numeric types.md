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
