## List subjects
### PHP-Database Interaction
1. Create a database connection
1. Perform a database query
1. Use returned data (if any)
1. Release returned data
1. Close the database connection
``` php
$db = mysqli_connect(DB_SERVER, DB_USER, DB_PASS, DB_NAME);
// Passing the server name, the user name and password to access MySQL.
// Assign  that handle to the variable DB.
$sql = "SELECT * FROM subjects ";
$sql .= "ORDER BY position ASC";
$subject_set = mysqli_query($db, $sql);

while($subject = mysqli_fetch_assoc($subject_set)){
// mysqli_fetch_assoc returns an associative array
  echo $subject['menu_name'];
}

mysqli_free_result($subject_set);
mysqli_close($db);
// close the database connection
``` 
> function `h` is the shortcut of the function `htmlspecialchars` to prevents cross site scripting.
## Add pages for each subject
### query_functions.php
```php
  function find_pages_by_subject_id($subject_id) {
    global $db;

    $sql = "SELECT * FROM pages ";
    $sql .= "WHERE subject_id='" . db_escape($db, $subject_id) . "' ";
    $sql .= "ORDER BY position ASC";
    $result = mysqli_query($db, $sql);
    confirm_result_set($result);
    return $result;
  }
```
### public_navigation.php
``` php
<navigation>
  <?php $nav_subjects = find_all_subjects(); ?>
  <ul class="subjects">
    <?php while($nav_subject = mysqli_fetch_assoc($nav_subjects)) { ?>
      <li>
        <a href="<?php echo url_for('index.php'); ?>">
          <?php echo h($nav_subject['menu_name']); ?>
        </a>

        <?php $nav_pages = find_pages_by_subject_id($nav_subject['id']); ?>
        <ul class="pages">
          <?php while($nav_page = mysqli_fetch_assoc($nav_pages)) { ?>
            <li>
              <a href="<?php echo url_for('index.php'); ?>">
                <?php echo h($nav_page['menu_name']); ?>
              </a>
            </li>
          <?php } // while $nav_pages ?>
        </ul>
        <?php mysqli_free_result($nav_pages); ?>

      </li>
    <?php } // while $nav_subjects ?>
  </ul>
  <?php mysqli_free_result($nav_subjects); ?>
</navigation>
```
## Add page content
Add `public_navigation.php` to private-shared folder.
## Use navigation to select pages

## Highlight the current page

## Challenge: Collapsing navigation
* Only list pages for the currently selected subject.
* No JavaScript
* Each subject name is a link
* Clicking subject shows its pages; hides others
* Show content for the first page under the subject

## Solution: Collapsing navigation