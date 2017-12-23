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