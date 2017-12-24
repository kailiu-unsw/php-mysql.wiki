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