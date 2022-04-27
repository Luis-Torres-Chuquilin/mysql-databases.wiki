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
