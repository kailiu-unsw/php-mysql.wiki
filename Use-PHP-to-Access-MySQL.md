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