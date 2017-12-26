## List subjects
### PHP-Database Interaction
1. Create a database connection
1. Perform a database query
1. Use returned data (if any)
1. Release returned data
1. Close the database connection
``` php
$db = mysqli_connect(DB_SERVER, DB_USER, DB_PASS, DB_NAME);

$sql = "SELECT * FROM subjects ";
$sql .= "ORDER BY position ASC";
$subject_set = mysqli_query($db, $sql);

while($subject = mysqli_fetch_assoc($subject_set)){
  echo $subject['menu_name'];
}

mysqli_free_result($subject_set);
mysqli_close($db);
``` 
## Add pages for each subject

## Add page content

## Use navigation to select pages

## Highlight the current page

## Challenge: Collapsing navigation

## Solution: Collapsing navigation