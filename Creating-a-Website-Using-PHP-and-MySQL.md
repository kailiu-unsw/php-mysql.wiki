# PHP + MySQL
## Use PHP to Access MySQL
### Creating Files
Firstly, create `database.php`, and  `db_credentials.php`.
### `db_credentials.php`
Creating two functions `db_connect` , and `db_disconnect`.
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

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
 
```python
s = "Python syntax highlighting"
print s
```
 
```
No language indicated, so no syntax highlighting. 
But let's throw in a <b>tag</b>.
```