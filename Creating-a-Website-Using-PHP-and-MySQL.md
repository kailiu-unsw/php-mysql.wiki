# PHP + MySQL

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

## Use PHP to Access MySQL
### Creating Files

<div align="center"> 
<img src="https://github.com/kailiu-unsw/php-mysql/blob/master/images/Screen%20Shot%202017-12-13%20at%201.00.35%20pm.png" width="40%" height="40%" />
<br/>
<b> File Directory </b>
 </div>

Firstly, create `database.php`, and  `db_credentials.php` in the **private** folder.

### db_credentials.php
In `db_credentials.php`, we define `hostname`, `username`, `password` and `database_name`. Put your own information in this section.
```php
<?php

define("DB_SERVER", "localhost");
define("DB_USER", "username");
define("DB_PASS", "password");
define("DB_NAME", "database_name");

?>
```
### database.php
1. Require once of `db_credentials.php `.
2. Creating two functions `db_connect` , and `db_disconnect`.
```php
<?php
    require_once('db_credentials.php')
    function db_connect(){
        $connection = mysqli_connect(DB_SERVER，DB_USER, DB_PASS, DB_NAME);
    }

    function db_disconnect($connection) {
      if(isset($conenction)) {
        mysqli_close($connection);
      }
    }
?>
```
### initialize.php
Define `$db`.
```php
$db = db_connect();
```
------------------
`initialize.php` is at the **private** folder, the file is use to define some variable and require others files in this website.
### Disconnect at footer.
In order to save system resource, it's better to disconnect the MySQL at the end of the page.
```
<?php
  db_disconnect($db);
?>
```
## More Information
An example of `initialize.php`.
```php
<?php
  ob_start(); // output buffering is turned on

  // Assign file paths to PHP constants
  // __FILE__ returns the current path to this file
  // dirname() returns the path to the parent directory
  define("PRIVATE_PATH", dirname(__FILE__));
  define("PROJECT_PATH", dirname(PRIVATE_PATH));
  define("PUBLIC_PATH", PROJECT_PATH . '/public');
  define("SHARED_PATH", PRIVATE_PATH . '/shared');

  // Assign the root URL to a PHP constant
  // * Do not need to include the domain
  // * Use same document root as webserver
  // * Can set a hardcoded value:
  // define("WWW_ROOT", '/~kevinskoglund/globe_bank/public');
  // define("WWW_ROOT", '');
  // * Can dynamically find everything in URL up to "/public"
  $public_end = strpos($_SERVER['SCRIPT_NAME'], '/public') + 7;
  $doc_root = substr($_SERVER['SCRIPT_NAME'], 0, $public_end);
  define("WWW_ROOT", $doc_root);

  require_once('functions.php');
  require_once('database.php');

  $db = db_connect();
?>
```
## PHP-Database Interaction
1. Create a database connection
2. Perform a database query
3. Use returned data (if any)
4. Release returned data
5. Close the database connection

``` php
mysqli_query($connection, $query)
```
Free result to free up memory of server.
```php
mysqli_free_result($result_set)
```

##  Work with Retrived Data
* `mysqli_fetch_row` **Results are in a standard array** ['1', 'About Globe Bank', '1', '1'] **Keys are integers** `echo $subject[1]`
* `mysqli_fetch_assoc` **Results are in an associative array** ['id' => '1', 'menu_name" => 'About Globe Bank', 'position' => '1', 'visible' => '1'] **Keys are column names** `echo $subject['menu_name']`
* `mysqli_fetch_array` **Results in either or both types of arrays** `MYSQL_NUM`, `MYSQL_ASSOC`, `MYSQL_BOTH`.

```php
$result = find_all_subject();

$count = mysqli_num_row($result);
for ($i = 0; $i < $count; $i++) {
  $subject = mysqli_fetch_assoc($result);
  echo $subject['menu_name'];
}
```

```php
$result = find_all_subjects();

while($subject = mysqli_fetch_assoc($result)) {
  echo $subject ['menu_name'];
}
```
### db_connect_guide.php
> This file shows steps connecting MySQL to PHP.
```php
<?php

// This guide demonstrates the five fundamental steps
// of database interaction using PHP.

// Credentials
$dbhost = 'localhost';
$dbuser = 'webuser';
$dbpass = 'secretpassword';
$dbname = 'globe_bank';

// 1. Create a database connection
$connection = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

// 2. Perform database query
$query = "SELECT * FROM subjects";
$result_set = mysqli_query($connection, $query);

// 3. Use returned data (if any)
while($subject = mysqli_fetch_assoc($result_set)) {
  echo $subject["menu_name"] . "<br />";
}

// 4. Release returned data
mysqli_free_result($result_set);

// 5. Close database connection
mysqli_close($connection);

?>
```
## Trouble Shooting
* `mysqli_connect_errno()`
* `mysqli_connect_error()`
### Database connection failed: No such file or directory
> Database connection failed: No such file or directory (2002)
``` php
<?php

define("DB_SERVER", "localhost");
define("DB_USER", "username");
define("DB_PASS", "password");
define("DB_NAME", "database_name");

?>
```
### db_connection_guide.php (with error handling)
> This file is not a file used in the website, and it is just a guide of MySQL and PHP connection.
``` php
<?php

// This guide demonstrates the five fundamental steps
// of database interaction using PHP.

// Credentials
$dbhost = 'localhost';
$dbuser = 'webuser';
$dbpass = 'secretpassword';
$dbname = 'globe_bank';

// 1. Create a database connection
$connection = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

// Test if connection succeeded
if(mysqli_connect_errno()) {
  $msg = "Database connection failed: ";
  $msg .= mysqli_connect_error();
  $msg .= " (" . mysqli_connect_errno() . ")";
  exit($msg);
}

// 2. Perform database query
$query = "SELECT * FROM subjects";
$result_set = mysqli_query($connection, $query);

// Test if query succeeded
if (!$result_set) {
	exit("Database query failed.");
}

// 3. Use returned data (if any)
while($subject = mysqli_fetch_assoc($result_set)) {
  echo $subject["menu_name"] . "<br />";
}

// 4. Release returned data
mysqli_free_result($result_set);

// 5. Close database connection
mysqli_close($connection);

?>
```
### database.php
Add new functions to `database.php`
```php
<?php

  require_once('db_credentials.php');

  function db_connect() {
    $connection = mysqli_connect(DB_SERVER, DB_USER, DB_PASS, DB_NAME);
    confirm_db_connect(); // This is a new function defined in this file.
    return $connection;
  }

  function db_disconnect($connection) {
    if(isset($connection)) {
      mysqli_close($connection);
    }
  }
  function confirm_db_connect() {
    if(mysqli_connect_errno()) {
      $msg = "Database connection failed: ";
      $msg .= mysqli_connect_error();
      $msg .= " (" . mysqli_connect_errno() . ")";
      exit($msg);
      // From step 1 of db_connection_guide.php
    }
  }

  function confirm_result_set($result_set) {
    if (!$result_set) {
    	exit("Database query failed.");
    }
  }

?>
```
### query_functions.php
``` php
<?php

  function find_all_subjects() {
    global $db;

    $sql = "SELECT * FROM subjects ";
    $sql .= "ORDER BY position ASC";
    //echo $sql;
    $result = mysqli_query($db, $sql);
    confirm_result_set($result); // This line is the new line added.
    return $result;
  }

  function find_all_pages(){
    global $db;

    $sql = "SELECT * FROM pages ";
    $sql .= "ORDER BY position ASC";
    $result = mysqli_query($db, $sql);
    confirm_result_set($result);
    return $result;
  }
?>
```
**Solution**
>  Change `"localhost"` to "127.0.0.1".
Reference https://stackoverflow.com/questions/13769504/mysqlimysqli-hy000-2002-cant-connect-to-local-mysql-server-through-sock

<div align="center"> 
<img src="https://github.com/kailiu-unsw/php-mysql/blob/master/images/subject_page.jpeg" width="100%" height="100%" />
<br/>
<b> Subject Page </b>
 </div>

## CRUD with PHP

### Find a Single Record
* Use SELECT query
* WHERE uses record identifier, primary key
* Must send and retrieve subjects.id
* Returns a result set containing one row

### show.php
``` php
<?php require_once('../../../private/initialize.php'); ?>

<?php
// $id = isset($_GET['id']) ? $_GET['id'] : '1';
$id = $_GET['id'] ?? '1'; // PHP > 7.0
?>

<?php $page_title = 'Show Subject'; ?>
<?php include(SHARED_PATH . '/staff_header.php'); ?>

<div id="content">

  <a class="back-link" href="<?php echo url_for('/staff/subjects/index.php'); ?>">&laquo; Back to List</a>

  <div class="subject show">

    Subject ID: <?php echo h($id); ?>

  </div>

</div>
```
### query_functions.php
> Add a new function to `query_functions.php`
``` php
  function find_subject_by_id($id) {
    global $db;

    $sql = "SELECT * FROM subjects ";
    $sql .= "WHERE id='" . $id . "'";
    $result = mysqli_query($db, $sql);
    confirm_result_set($result);
    $subject = mysqli_fetch_assoc($result);
    mysqli_free_result($result);
    return $subject; // returns an assoc. array
  }
```
### show.php
globe_bank/public/staff/subjects/show.php
``` php
<?php require_once('../../../private/initialize.php'); ?>

$subject = find_subject_by_id($id); //Use the function `find_subject_by_id`
?>

<?php $page_title = 'Show Subject'; ?>
<?php include(SHARED_PATH . '/staff_header.php'); ?>

<div id="content">

  <a class="back-link" href="<?php echo url_for('/staff/subjects/index.php'); ?>">&laquo; Back to List</a>

  <div class="subject show">

    <h1>Subject: <?php echo h($subject['menu_name']); ?></h1>

    <div class="attributes">
      <dl>
        <dt>Menu Name</dt>
        <dd><?php echo h($subject['menu_name']); ?></dd>
      </dl>
      <dl>
        <dt>Position</dt>
        <dd><?php echo h($subject['position']); ?></dd>
      </dl>
      <dl>
        <dt>Visible</dt>
        <dd><?php echo $subject['visible'] == '1' ? 'true' : 'false'; ?></dd>
      </dl>
    </div>

  </div>

</div>
```
<div align="center"> 
<img src="https://github.com/kailiu-unsw/php-mysql/blob/master/images/subject_view.jpeg" width="100%" height="100%" />
<br/>
<b> Subject View </b>
 </div>

### Use form data to create records
This is a two page form submission. `new.php` is submitted to `create.php`.
``` php
<form action="<?php echo url_for('/staff/subjects/create.php'); ?>" method="post">
```
creat.php
``` php
<?php

require_once('../../../private/initialize.php');

if(is_post_request()) {

  // Handle form values sent by new.php

  $menu_name = $_POST['menu_name'] ?? '';
  $position = $_POST['position'] ?? '';
  $visible = $_POST['visible'] ?? '';

  $sql = "INSERT INTO subjects ";
  $sql .= "(menu_name, position, visible) ";
  $sql .= "VALUES (";
  $sql .= "'" . $menu_name . "',";
  $sql .= "'" . $position . "',";
  $sql .= "'" . $visible . "'";
  $sql .= ")";
  $result = mysqli_query($db, $sql);
  // For INSERT statements, $resultis true/false
  if ($result) {
    $new_id = mysqli_insert_id($db);
    redirect_to(url_for('/staff/subjects/show.php?id=' . $new_id));
  } else {
    // INSERT failed
    echo mysqli_error($db);
    db_disconnect($db);
    exit;

  }
  //echo "Form parameters<br />";
  //echo "Menu name: " . $menu_name . "<br />";
  //echo "Position: " . $position . "<br />";
  //echo "Visible: " . $visible . "<br />";
} else {
  redirect_to(url_for('/staff/subjects/new.php'));
}

?>
```

>  A small mistack like `$sql = "VALUES (";` (the corrected one is `$sql .= "VALUES (";` ), could lead to a error.

Error
```
You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'VALUES ('d','1','0')' at line 1 
```
### SQL Update (Update)
``` php
UPDATE table
SET col1 = 'this', col2 = 'that'
WHERE id = 1;
```
* Use UPDATE query
* Updating a single record requires subjects.id
* Usually from form data
* Return true or false

Nomally, we want the record to be displayed when we tried to edit something on the website.

<div align="center"> 
<img src="https://github.com/kailiu-unsw/php-mysql/blob/master/images/Screen%20Shot%202017-12-20%20at%205.01.09%20pm.png?raw=true" width="40%" height="40%" />
<br/>
<b> Record displayed when we edit something </b>
 </div>

``` php
$subject = find_subject_by_id($id);
<input type="text" name="menu_name" value="<?php echo h($subject['menu_name']); ?>" />
```
### edit.php
``` php
<?php

require_once('../../../private/initialize.php');

if(!isset($_GET['id'])) {
  redirect_to(url_for('/staff/subjects/index.php'));
}
$id = $_GET['id'];

$subject = find_subject_by_id($id);

if(is_post_request()) {

  // Handle form values sent by new.php

  $menu_name = $_POST['menu_name'] ?? '';
  $position = $_POST['position'] ?? '';
  $visible = $_POST['visible'] ?? '';

  echo "Form parameters<br />";
  echo "Menu name: " . $menu_name . "<br />";
  echo "Position: " . $position . "<br />";
  echo "Visible: " . $visible . "<br />";
}

?>

<?php $page_title = 'Edit Subject'; ?>
<?php include(SHARED_PATH . '/staff_header.php'); ?>

<div id="content">

  <a class="back-link" href="<?php echo url_for('/staff/subjects/index.php'); ?>">&laquo; Back to List</a>

  <div class="subject edit">
    <h1>Edit Subject</h1>

    <form action="<?php echo url_for('/staff/subjects/edit.php?id=' . h(u($id))); ?>" method="post">
      <dl>
        <dt>Menu Name</dt>
        <dd><input type="text" name="menu_name" value="<?php echo h($subject['menu_name']); ?>" /></dd>
      </dl>
      <dl>
        <dt>Position</dt>
        <dd>
          <select name="position">
            <option value="1"<?php if($subject['position'] == "1") { echo " selected"; } ?>>1</option>
          </select>
        </dd>
      </dl>
      <dl>
        <dt>Visible</dt>
        <dd>
          <input type="hidden" name="visible" value="0" />
          <input type="checkbox" name="visible" value="1"<?php if($subject['visible'] == "1") { echo " checked"; } ?> />
        </dd>
      </dl>
      <div id="operations">
        <input type="submit" value="Edit Subject" />
      </div>
    </form>

  </div>

</div>

<?php include(SHARED_PATH . '/staff_footer.php'); ?>
```
**Bugs in this section**
1. Forget to add `$subject['id'] = $id;`. => The page is unable to load.
2. Forget to add `;` in the line `    redirect_to(url_for('/staff/subjects/show.php?id' . $id));` => The page is unable to load.
3. Change the word `subjects` to `subject`.  `$sql = "UPDATE subjects SET ";` (The correct one.) =>
``` php
You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''edited_name', position'1', visible'1', WHERE id='5' LIMIT 1' at line 1
```
4. Didn't add `=`. `  $sql .= "menu_name='" . $subject['menu_name'] . "', ";` => mysqli syntax error.
5. Forget to add `=`. `    redirect_to(url_for('/staff/subjects/show.php?id=' . $id));` The database could update back couldn't send back to `show.php` correctly.
6. Change `$result = mysqli_query($db, $sql);`. into   `$subject = mysqli_query($db, $sql);`.

### edit.php (the part of connecting to the database)
```php
<?php

require_once('../../../private/initialize.php');

if(!isset($_GET['id'])) {
  redirect_to(url_for('/staff/subjects/index.php'));
}
$id = $_GET['id'];

if(is_post_request()) {
  // Handle form values sent by new.php
  $subject = [];
  $subject['id'] = $id;
  $subject['menu_name'] = $_POST['menu_name'] ?? '';
  $subject['position'] = $_POST['position'] ?? '';
  $subject['visible'] = $_POST['visible'] ?? '';

  $sql = "UPDATE subjects SET ";
  $sql .= "menu_name='" . $subject['menu_name'] . "', ";
  $sql .= "position='" . $subject['position'] . "', ";
  $sql .= "visible='" . $subject['visible'] . "' ";
  $sql .= "WHERE id='" . $subject['id'] . "' ";
  $sql .= "LIMIT 1";
  // This line is for security.

  $result = mysqli_query($db, $sql);
  // For UPDATE staments, $result is true/false.
  if ($result) {
    redirect_to(url_for('/staff/subjects/show.php?id=' . $id));
  } else {
    // UPDATE failed
    echo mysqli_error($db);
    db_disconnect($db);
    exit;
  }

} else {
  $subject = find_subject_by_id($id);
}

?>

<?php $page_title = 'Edit Subject'; ?>
<?php include(SHARED_PATH . '/staff_header.php'); ?>

<div id="content">

  <a class="back-link" href="<?php echo url_for('/staff/subjects/index.php'); ?>">&laquo; Back to List</a>

  <div class="subject edit">
    <h1>Edit Subject</h1>

    <form action="<?php echo url_for('/staff/subjects/edit.php?id=' . h(u($id))); ?>" method="post">
      <dl>
        <dt>Menu Name</dt>
        <dd><input type="text" name="menu_name" value="<?php echo h($subject['menu_name']); ?>" /></dd>
      </dl>
      <dl>
        <dt>Position</dt>
        <dd>
          <select name="position">
            <option value="1"<?php if($subject['position'] == "1") { echo " selected"; } ?>>1</option>
          </select>
        </dd>
      </dl>
      <dl>
        <dt>Visible</dt>
        <dd>
          <input type="hidden" name="visible" value="0" />
          <input type="checkbox" name="visible" value="1"<?php if($subject['visible'] == "1") { echo " checked"; } ?> />
        </dd>
      </dl>
      <div id="operations">
        <input type="submit" value="Edit Subject" />
      </div>
    </form>

  </div>

</div>

<?php include(SHARED_PATH . '/staff_footer.php'); ?>

```

### Form options form database data
The from only support one number "1".
``` php
<select name="position">
  <option value="1"<?php if($subject['position'] == "1") { echo " selected"; } ?>>1</option>
</select>
```


``` php
<select name="position">
<?php
  for($i=1; $i <= $subject_count; $i++) {
    echo "<option value=\"{$i}\"";
    if($subject["position"] == $i) {
      echo " selected";
    }
    echo ">{$i}</option>";
  }
?>
</select>
```

``` php
if(is_post_request()) {

  // Handle form values sent by new.php

  $subject = [];
  $subject['id'] = $id;
  $subject['menu_name'] = $_POST['menu_name'] ?? '';
  $subject['position'] = $_POST['position'] ?? '';
  $subject['visible'] = $_POST['visible'] ?? '';

  $result = update_subject($subject);
  redirect_to(url_for('/staff/subjects/show.php?id=' . $id));

} else {
  // if it is get request instead of postrequest.
  $subject = find_subject_by_id($id);

  $subject_set = find_all_subjects();
  $subject_count = mysqli_num_rows($subject_set);
  mysqli_free_result($subject_set);

}

?>
```

These lines define $subject_count.
``` php
  $subject_set = find_all_subjects();
  $subject_count = mysqli_num_rows($subject_set);
  mysqli_free_result($subject_set);
```

### new.php
``` php
<?php

require_once('../../../private/initialize.php');

$subject_set = find_all_subjects();
$subject_count = mysqli_num_rows($subject_set) + 1;
mysqli_free_result($subject_set);

$subject = [];
$subject["position"] = $subject_count;

?>
```
``` php
          <select name="position">
          <?php
            for($i=1; $i <= $subject_count; $i++) {
              echo "<option value=\"{$i}\"";
              if($subject["position"] == $i) {
                echo " selected";
              }
              echo ">{$i}</option>";
            }
          ?>
          </select>
```

### Create.php
Before

``` php
<?php

require_once('../../../private/initialize.php');

if(is_post_request()) {

  // Handle form values sent by new.php

  $menu_name = $_POST['menu_name'] ?? '';
  $position = $_POST['position'] ?? '';
  $visible = $_POST['visible'] ?? '';

  $result = insert_subject($menu_name, $position, $visible);
  $new_id = mysqli_insert_id($db);
  redirect_to(url_for('/staff/subjects/show.php?id=' . $new_id));

} else {
  redirect_to(url_for('/staff/subjects/new.php'));
}

?>

```

After

``` php
<?php

require_once('../../../private/initialize.php');

if(is_post_request()) {

  // Handle form values sent by new.php
  $subject = [];
  $subject['menu_name'] = $_POST['menu_name'] ?? '';
  $subject['position'] = $_POST['position'] ?? '';
  $subject['visible'] = $_POST['visible'] ?? '';

  $result = insert_subject($subject);
  $new_id = mysqli_insert_id($db);
  redirect_to(url_for('/staff/subjects/show.php?id=' . $new_id));

} else {
  redirect_to(url_for('/staff/subjects/new.php'));
}

?>
```

### query_functions.php

Before
``` php
  function insert_subject($menu_name, $position, $visible) {

  }
```

After
``` php
<?php

  function find_all_subjects() {

  }

  function find_subject_by_id($id) {

  }

  function insert_subject($subject) {

  }

  function update_subject($subject) {

  }

  function find_all_pages() {

  }

?>
```

Deleta a Record
* Use DELETE query
* Deleting a single record requires `subjects.id`
* Form is optional; POST is best practice
* Returns true or false
``` php
if(is_post_request()) {
  $sql = "DELETE FROM subjects ";
  $sql .= "WHERE id='" . $id . "' ";
  $sql .= "LIMIT 1";
  $result = mysqli_query($db, $sql);

  // For DELETE statements, $result is true/false
  if($result) {
    redirect_to(url_for('/staff/subjects/index.php'));
  } else {
    // DELETE failed
    echo mysqli_error($db);
    db_disconnect($db);
    exit;
  }

}
```