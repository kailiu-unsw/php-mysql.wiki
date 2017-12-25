## Understand SQL Injection

``` php
    $sql = "INSERT INTO subjects ";
    $sql .= "(menu_name, position, visible) ";
    $sql .= "VALUES (";
    $sql .= "'" . $subject['menu_name'] . "',";
    $sql .= "'" . $subject['position'] . "',";
    $sql .= "'" . $subject['visible'] . "'";
    $sql .= ")";
    $result = mysqli_query($db, $sql);
    // For INSERT statements, $result is true/false
```

``` php
   $subject['menu_name'] = "David's Story"
```

``` php
   "INSERT INTO subjects (menu_name, position, visible) VALUES ('David's Story', '1', '1')"
```
### SQL Injection
* Execute arbitrary SQL requests
* Craft string to manipulate SQL syntax and inject code
* Any query which uses dynamic-data is vulnerable
* URL parameters, form data, cookies, database data

* "SQLi"
* Single biggest security concern
* Ranked # 1 security threat by OWASP
* Easy for attackers to detect and exploit
* Gives access to large amounts of important data
* Web applications have high level of access
* Circumvents normal access controls
* Bypass application authentication
* Steal data
* Alter data
* Destroy data

``` php
$sql = "SELECT * subjects WHERE id =' " . $id . " ' ";
$ id = " '; DROP TABLE payments; -- ";
```

`SELECT * FROM subjects WHERE id = ''; DROP TABLE payments; --')"`

## Sanitize Data for SQL
* Convert characters with meaning in SQL syntax to data
* Add a backslash before all single quotes `$subject['menu_name'] = "David\ 's Story";`
1. `addslashes($string)`
1. `mysqli_real_escape_string($db, $string)`
Because `mysqli_real_escape_string` is too long, we can define a function.
``` php
function db_escape($connection, $string) {
  return mysqli_real_escape_string($connection, $string);
}
```

``` php
$sql = "SELECT * subjects ";
$sql .= "WHERE id='" . db_escape($db, $id) . "'";
$id = "'; DROP TABLE payments; --";
"SELECT * FROM subjects WHERE id = '\'; DROP TABLE payments; --')"
```

## SQL and Single-Quoted Values
* Required for strings, dates, and times.
* Not required fro numbers and booleans.
* Small performance penalty to convert to correct type
* Large security benefit to quoting all values

``` php
$sql = "SELECT * subjects ";
$sql .= "WHERE id=" . db_escape($db, $id);
$id = "1; DROP TABLE payments";
```
``` php
"SELECT * FROM subjects WHERE id=1; DROP TABLE payments"
```
### Delimit Data Values
* Put single quotes around all values
* Helps prevent SQL injection
* Forces attackers to circumvent data delimiters

``` php
$sql = "SELECT * subjects";
$sql .= "WHERE id=" . (int) $id;

$id = "1; DROP TABLE payments";
"SELECT * FROM subjects WHERE id=1"
```
### Prepared Statements
``` mysql
INSERT INTO subjects
(menu_name, position, visible)
VALUES
(?, ?, ?)
```
* Prepare statement once and reuse it many times
* Can be faster
* Separate the query from the dynamic data
* Prevent SQL injection
