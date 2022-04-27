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
