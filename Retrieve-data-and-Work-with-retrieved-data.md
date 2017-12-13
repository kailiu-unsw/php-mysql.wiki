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

***