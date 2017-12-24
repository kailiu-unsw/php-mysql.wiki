# Understand SQL Injection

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