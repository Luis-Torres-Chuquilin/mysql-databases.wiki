<!-- @format -->

```sql
show tables;

use world;

--  ORDER BY
-- select * from segment ORDER BY idSegment DESC;

 --  CREATE TABLES
CREATE TABLE posts( id INT auto_increment PRIMARY KEY, text varchar(100), user int, email varchar(100) );
create table users ( id int auto_increment primary key, avatar varchar(100), username varchar(100) );
create table chats ( id int auto_increment primary key, firstName varchar(100), lastName varchar(100), email varchar(100));
create table users_chats ( id int auto_increment primary key , userId int, chatId int, foreign key(userId) references users(id), foreign key(chatId) references chats(id)  );
create table messages ( id int auto_increment primary key , userId int, chatId int, foreign key(userId) references users(id), foreign key(chatId) references chats(id)  );

select * from users_chats;
describe users_chats;
describe messages;
describe users;
show tables;
select * from users;

-- ALTER TABLES
ALTER TABLE users
RENAME COLUMN email TO username;

ALTER TABLE users
DROP COLUMN user;

ALTER TABLE users
ADD email VARCHAR(100) unique;

ALTER TABLE users
ADD password VARCHAR(100) unique;

ALTER TABLE posts
ADD userId int ;

ALTER TABLE users_chats
	ADD createdAt TIMESTAMP;

ALTER TABLE users_chats
	ADD updatedAt TIMESTAMP;

ALTER TABLE messages
	ADD text VARCHAR(100);

ALTER TABLE posts
		ADD FOREIGN KEY (userId) REFERENCES users(id);

-- SELECT TABLES
select * from posts;
select * from users;
select * from chats;
select * from messages;
select * from users_chats;


-- DESCRIBE - DROP
describe posts;
describe users;
describe users_chats;
describe messages;

drop table posts;
drop table users;
drop table messages;

-- INSER INTO
insert into posts ( text, user, email)
		VALUES ('Boy',  1 , 'george@gmail.com'), ('George',  2 , 'mycs@gmail.com'),
				('David',  3 , 'daid@gmail.com'), ('Bette',  4 , 'calaga@gmail.com');

insert into chats ( firstName, lastName, email)
		VALUES ('Boy',  'casiaro' , 'george@gmail.com'), ('George',  'casiaro' , 'mycs@gmail.com'),
				('David',  'casiaro' , 'daid@gmail.com'), ('Bette',  'casiaro', 'calaga@gmail.com');

select * from posts;

SELECT `id`, `avatar`, `username` FROM `Users` AS `User` WHERE `User`.`id` = 8;

 SELECT `id`, `text`, `email`, `user`, `userId`, `UserId` , `EmaIl` FROM `Posts` AS `Post`;

 select * from posts;



 SELECT `Chat`.`id`, `Chat`.`firstName`, `Chat`.`lastName`, `Chat`.`email`, `Users`.`id` AS `Users.id`, `Users`.`avatar` AS `Users.avatar`, `Users`.`username` AS `Users.username`, `Users->users_chats`.`createdAt` AS `Users.users_chats.createdAt`, `Users->users_chats`.`updatedAt` AS `Users.users_chats.updatedAt`, `Users->users_chats`.`ChatId` AS `Users.users_chats.ChatId`, `Users->users_chats`.`UserId` AS `Users.users_chats.UserId`, `Messages`.`id` AS `Messages.id`, `Messages`.`text` AS `Messages.text`, `Messages`.`userId` AS `Messages.userId`, `Messages`.`chatId` AS `Messages.chatId`, `Messages`.`ChatId` AS `Messages.ChatId`, `Messages`.`UserId` AS `Messages.UserId` FROM `Chats` AS `Chat` INNER JOIN ( `users_chats` AS `Users->users_chats` INNER JOIN `Users` AS `Users` ON `Users`.`id` = `Users->users_chats`.`UserId` AND `Users->users_chats`.`userId` = 1) ON `Chat`.`id` = `Users->users_chats`.`ChatId` LEFT OUTER JOIN `Messages` AS `Messages` ON `Chat`.`id` = `Messages`.`ChatId`;
 SELECT `User`.`id`, `User`.`avatar`, `User`.`username`, `users_chats`.`createdAt` AS `users_chats.createdAt`, `users_chats`.`updatedAt` AS `users_chats.updatedAt`, `users_chats`.`ChatId` AS `users_chats.ChatId`, `users_chats`.`UserId` AS `users_chats.UserId` FROM `Users` AS `User` INNER JOIN `users_chats` AS `users_chats` ON `User`.`id` = `users_chats`.`UserId` AND `users_chats`.`ChatId` = 4;
 SELECT `User`.`id`, `User`.`avatar`, `User`.`username`, `users_chats`.`createdAt` AS `users_chats.createdAt`, `users_chats`.`updatedAt` AS `users_chats.updatedAt`, `users_chats`.`ChatId` AS `users_chats.ChatId`, `users_chats`.`UserId` AS `users_chats.UserId` FROM `Users` AS `User` INNER JOIN `users_chats` AS `users_chats` ON `User`.`id` = `users_chats`.`UserId` AND `users_chats`.`ChatId` = 1;
SELECT `User`.`id`, `User`.`avatar`, `User`.`username`, `users_chats`.`createdAt` AS `users_chats.createdAt`, `users_chats`.`updatedAt` AS `users_chats.updatedAt`, `users_chats`.`ChatId` AS `users_chats.ChatId`, `users_chats`.`UserId` AS `users_chats.UserId` FROM `Users` AS `User` INNER JOIN `users_chats` AS `users_chats` ON `User`.`id` = `users_chats`.`UserId` AND `users_chats`.`ChatId` = 3;

```
