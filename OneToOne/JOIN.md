<!-- @format -->

# Relation ONE TO MANY

# DELETE ON CASCADE

```sql

-- WORKING WITH ON DELETE CASCADE

CREATE TABLE customers(
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE orders(
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_date DATE,
    amount DECIMAL(8,2),
    customer_id INT,
    FOREIGN KEY(customer_id)
        REFERENCES customers(id)
        ON DELETE CASCADE
);


INSERT INTO customers (first_name, last_name, email)
VALUES ('Boy', 'George', 'george@gmail.com'),
       ('George', 'Michael', 'gm@gmail.com'),
       ('David', 'Bowie', 'david@gmail.com'),
       ('Blue', 'Steele', 'blue@gmail.com'),
       ('Bette', 'Davis', 'bette@aol.com');

INSERT INTO orders (order_date, amount, customer_id)
VALUES ('2016/02/10', 99.99, 1),
       ('2017/11/11', 35.50, 1),
       ('2014/12/12', 800.67, 2),
       ('2015/01/03', 12.50, 2),
       ('1999/04/11', 450.25, 5);


DELETE FROM customers WHERE email='george@gmail.com'

```

# Add a Foreign Key to a column that has already been created

```sql

CREATE TABLE customers( id INT  auto_increment PRIMARY KEY, first_name VARCHAR(100), last_name VARCHAR(100), email VARCHAR(100));


CREATE TABLE orders(	id INT AUTO_INCREMENT PRIMARY KEY, order_date DATE, amount DECIMAL(8,2), customer_id INT);

-- Creating the customers and orders tables
INSERT INTO customers (first_name, last_name, email)
		VALUES ('Boy',  'George' , 'george@gmail.com'), ('George',  'Mycael' , 'mycs@gmail.com'),
				('David',  'Bowee' , 'daid@gmail.com'), ('Bette',  'Calagan' , 'calaga@gmail.com'),
        ('Polina',  'Torres' , 'calaga@gmail.com');

-- Inserting some customers and orders
INSERT INTO orders (order_date, amount, customer_id)
		VALUES ('2016/02/10', 99.99, 1),
				('2017/02/10', 29.99, 1),
				('2014/02/10', 59.19, 2),
        ('2013/02/10', 94.11, 2),
        ('2019/02/10', 99.99, 5);

```

```sql
ALTER TABLE orders
		ADD FOREIGN KEY (customer_id) REFERENCES customers(id);
```

IF you add a customer_id that is not in the table customers, you will obtain an error, if you andd a row with customer_id = 99, you will get an error, it is not in the customer table.

# Select a particular row/data base on a particular last_name

```sql
SELECT * FROM orders WHERE customer_id=(
		SELECT id FROM customers WHERE last_name='George'
    );

```

# JOIN TABLES by a Foreign KEY

Here orders matter and how the data will be show

```sql
SELECT * FROM customers, orders WHERE customers.id = orders.customer_id;

SELECT * FROM orders, customers  WHERE customers.id = orders.customer_id;
```

# JOIN TABLES By INNER JOINS

```sql
SELECT * FROM orders
JOIN customers
    ON customers.id = orders.customer_id;

SELECT first_name, last_name, order_date, amount
FROM customers
JOIN orders
    ON customers.id = orders.customer_id;
```

# JOIN TABLES WITH GROUP BY AND ORDER BY

```sql
SELECT first_name, last_name, order_date, amount
FROM customers
JOIN orders
    ON customers.id = orders.customer_id
ORDER BY order_date;

--

SELECT
    first_name,
    last_name,
    SUM(amount) AS total_spent
FROM customers
JOIN orders
    ON customers.id = orders.customer_id
GROUP BY orders.customer_id
ORDER BY total_spent DESC;
```

# LEFT JOIN Connect all the rows in the first table

```sql
-- LEFT JOINS

SELECT * FROM customers
LEFT JOIN orders
    ON customers.id = orders.customer_id;

SELECT first_name, last_name, order_date, amount
FROM customers
LEFT JOIN orders
    ON customers.id = orders.customer_id;


SELECT
    first_name,
    last_name,
    IFNULL(SUM(amount), 0) AS total_spent
FROM customers
LEFT JOIN orders
    ON customers.id = orders.customer_id
GROUP BY customers.id
ORDER BY total_spent;
```

# RIGHT JOIN

```SQL
SELECT
    IFNULL(first_name,'MISSING') AS first,
    IFNULL(last_name,'USER') as last,
    order_date,
    amount,
    SUM(amount)
FROM customers
RIGHT JOIN orders
    ON customers.id = orders.customer_id
GROUP BY first_name, last_name;

```
