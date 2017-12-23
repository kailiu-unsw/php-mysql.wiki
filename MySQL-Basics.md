## MySQL Bacis

### Login to MySQL
Can't login MySQL on a mac?
```
export PATH=/usr/local/mysql/bin:/usr/local/bin:$PATH
```

### Create, Select and Delete a Database
``` mysql
SHOW DATABASES;
CREATE DATABASE db_name;
USE db_name;
DROP DATABASE db_name;
```

``` mysql
GRANT ALL PRIVILEGES ON db_name.*
TO ‘username’@‘localhost’
IDENTIFIED BY ‘password’;
SHOW GRANTS FOR ‘username’ @ ‘localhost’;
GRANT ALL PRIVILEGES ON globe_bank.* TO ‘webuser’@‘localhost’ IDENTIFIED BY ’secretpassword’
```

``` mysql
CREATE TABLE table_name (
	column_name1 definition,
	column_name2 definition,
	column_name3 definition,
	options
);
```

``` mysql
SHOW TABLES;
SHOW COLUMNS FROM table_name;
DROP TABLE table_name;
```

### Create a Database Table
subjects
* id: primary key
* menu_name: string
* position: integer
* visible: boolean

``` mysql
CREATE TABLE subjects (
	id INT(11) NOT NULL AUTO_INCREMENT
	menu_name VARCHAR(255),
	position INT(3),
	visible TINYINT(1),
	PRIMARY KEY (id)
);
```

### CRUD
* Create
* Read
* Update
* Delete

``` mysql
SQL SELECT (Read)
SELECT *
FROM table
WHERE column1 = ‘some_text’
ORDER BY column1 ASC;

SQL INSERT(Create)
INSERT INTO table(col1, col2, col3)
VALUES(val1, val2, val3);

SQL UPDATE(Update)
UPDATE TABLE
SET col1 = ‘this’, col2 = ‘that’
WHERE id = 1;

SQL DELETE(Delete)
DELETE FROM table
WHERE id = 1;

Populate a MySQL table
SELECT * FROM subjects
```

``` mysql
INSERT INTO subjects (id, menu_name, position, visible) VALUES (1, ‘About Globe Bank’, 1, 1);

INSERT INTO subjects (menu_name, position, visible) VALUES (‘About Globe Bank’, 2, 1);
Better use this one!
```

``` mysql
SELECT * FROM subjects WHERE id=2;

SELECT * FROM subjects WHERE position = 3 AND visible=1;
```

``` mysql
UPDATE subjects SET position =‘4’ WHERE id=3;
```

``` mysql
DELETE FROM subjects WHERE id=4 LIMIT 1;
```

```mysql
SQL ADD INDEX
ALTER TABLE table
ADD INDEX index_name (column);
```

## Import subjects and pages tables and data
```mysql

mysql -u web user -p globe_bank < path/to/file.sql

```
## Forget MySQL Password
* Operating System: `CentOS 7`
* MySQL

1. Stop MySQL
```
systemctl stop mysqld
```
2. Set the mySQL environment option
``` 
systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"
```
3. Start mysql usig the options you just set
```
systemctl start mysqld
```
4. Login as root
```
mysql -u root
```
5. Update the root user password with these mysql commands
```
mysql> UPDATE mysql.user SET authentication_string = PASSWORD('MyNewPassword')
    -> WHERE User = 'root' AND Host = 'localhost';
mysql> FLUSH PRIVILEGES;
mysql> quit
```
6. Stop mysql
```
systemctl stop mysqld
```
7. Unset the mySQL envitroment option so it starts normally next time
```
systemctl unset-environment MYSQLD_OPTS
```
8. Start mysql normally:
```
systemctl start mysqld
```
9. Try to login using your new password:
```
mysql -u root -p
```
Reference: https://stackoverflow.com/questions/33510184/change-mysql-root-password-on-centos7

***