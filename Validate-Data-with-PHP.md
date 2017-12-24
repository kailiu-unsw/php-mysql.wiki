# Common data validation types
1.  Do not blindly trust user-provided data.
1.  Applications have data requirement
1.  Code must enforce requirements on user-provided data.
1.  "Validating data", "passing validations"

* Presence
* String length
* Type
* Inclusion in a set
* Fotmat
* Uniqueness
### validation_functions.php
``` php
<?php

  // is_blank('abcd')
  // * validate data presence
  // * uses trim() so empty spaces don't count
  // * uses === to avoid false positives
  // * better than empty() which considers "0" to be empty
  function is_blank($value) {
    return !isset($value) || trim($value) === '';
  }

  // has_presence('abcd')
  // * validate data presence
  // * reverse of is_blank()
  // * I prefer validation names with "has_"
  function has_presence($value) {
    return !is_blank($value);
  }

  // has_length_greater_than('abcd', 3)
  // * validate string length
  // * spaces count towards length
  // * use trim() if spaces should not count
  function has_length_greater_than($value, $min) {
    $length = strlen($value);
    return $length > $min;
  }

  // has_length_less_than('abcd', 5)
  // * validate string length
  // * spaces count towards length
  // * use trim() if spaces should not count
  function has_length_less_than($value, $max) {
    $length = strlen($value);
    return $length < $max;
  }

  // has_length_exactly('abcd', 4)
  // * validate string length
  // * spaces count towards length
  // * use trim() if spaces should not count
  function has_length_exactly($value, $exact) {
    $length = strlen($value);
    return $length == $exact;
  }

  // has_length('abcd', ['min' => 3, 'max' => 5])
  // * validate string length
  // * combines functions_greater_than, _less_than, _exactly
  // * spaces count towards length
  // * use trim() if spaces should not count
  function has_length($value, $options) {
    if(isset($options['min']) && !has_length_greater_than($value, $options['min'] - 1)) {
      return false;
    } elseif(isset($options['max']) && !has_length_less_than($value, $options['max'] + 1)) {
      return false;
    } elseif(isset($options['exact']) && !has_length_exactly($value, $options['exact'])) {
      return false;
    } else {
      return true;
    }
  }

  // has_inclusion_of( 5, [1,3,5,7,9] )
  // * validate inclusion in a set
  function has_inclusion_of($value, $set) {
  	return in_array($value, $set);
  }

  // has_exclusion_of( 5, [1,3,5,7,9] )
  // * validate exclusion from a set
  function has_exclusion_of($value, $set) {
    return !in_array($value, $set);
  }

  // has_string('nobody@nowhere.com', '.com')
  // * validate inclusion of character(s)
  // * strpos returns string start position or false
  // * uses !== to prevent position 0 from being considered false
  // * strpos is faster than preg_match()
  function has_string($value, $required_string) {
    return strpos($value, $required_string) !== false;
  }

  // has_valid_email_format('nobody@nowhere.com')
  // * validate correct format for email addresses
  // * format: [chars]@[chars].[2+ letters]
  // * preg_match is helpful, uses a regular expression
  //    returns 1 for a match, 0 for no match
  //    http://php.net/manual/en/function.preg-match.php
  function has_valid_email_format($value) {
    $email_regex = '/\A[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\Z/i';
    return preg_match($email_regex, $value) === 1;
  }

?> 
```
# Validate from values
* Validate data before creating and updating records.
* Same validations are often used for both.
* Put validation code in a reusable function.
* If validations fail, create or update is prevented.
* User needs to know what was wrong so they can fix it.
* Keep track of errors and report them.
* Reporting all errors at once is the best user experience.
### edit.php (before)
``` php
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

  $result = update_subject($subject);
  redirect_to(url_for('/staff/subjects/show.php?id=' . $id));

} else {

  $subject = find_subject_by_id($id);

  $subject_set = find_all_subjects();
  $subject_count = mysqli_num_rows($subject_set);
  mysqli_free_result($subject_set);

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

### query_functions.php

Add these line to function `insert_subject` and `update_subject`.
``` php
    $errors = validate_subject($subject);
    if(!empty($errors)) {
      return $errors; // return immediately stop the function
    }
```

Add a function `validate_subject` to `query_functions.php`
``` php
function validate_subject($subject) {

  $errors = [];
  
  // menu_name
  if(is_blank($subject['menu_name'])) {
    $errors[] = "Name cannot be blank.";
  }
  if(!has_length($subject['menu_name'], ['min' => 2, 'max' => 255])) {
    $errors[] = "Name must be between 2 and 255 characters.";
  }

  // position
  // Make sure we are working with an integer
  $postion_int = (int) $subject['position'];
  if($postion_int <= 0) {
    $errors[] = "Position must be greater than zero.";
  }
  if($postion_int > 999) {
    $errors[] = "Position must be less than 999.";
  }

  // visible
  // Make sure we are working with a string
  $visible_str = (string) $subject['visible'];
  if(!has_inclusion_of($visible_str, ["0","1"])) {
    $errors[] = "Visible must be true or false.";
  }

  return $errors;
}

```
### edit.php
``` php
  $result = update_subject($subject);
  if($result === true) {
    redirect_to(url_for('/staff/subjects/show.php?id=' . $id));
  } else {
    $errors = $result;
    var_dump($errors);
  }
```
> `if($result === true)` there is no space between `if` and `(`

# Display validation errors
* Repopulate form fields so user can fix them.
* Can indicate errors as a list.
* Can indicate errors field-by-field

``` php
$errors = [];
$errors['menu_name'] = "Name can't be blank.";

echo $errors;['menu_name'] ?? ''; // ?? is a new feature in PHP 7. If there is an error, show it.
If not, then use an empty string.

if(isset($errors['menu_name'])) {
  echo "<span class=\"error\">*</span>";
}
```
``` php
var_dump($errors);
```
is to display the error at the top of the webpage. This is not user-friendly, but we can use it as a debugging tool.

Add a function `display_errors` to `function.php`
``` php
function display_errors($errors=array()) {
  $output = '';
  if(!empty($errors)) {
    $output .= "<div class=\"errors\">";
    $output .= "Please fix the following errors:";
    $output .= "<ul>";
    foreach($errors as $error) {
      $output .= "<li>" . h($error) . "</li>";
    }
    $output .= "</ul>";
    $output .= "</div>";
  }
  return $output;
}
```

Add these code to `edit.php`
``` php
$errors = [];
```

``` php
    <?php echo display_errors($errors); ?>
```
An problem with `edit.php`: When user edit and make an error, they couldn't modify the "Position".
``` php
if(is_post_request()) {

  // Handle form values sent by new.php

  $subject = [];
  $subject['id'] = $id;
  $subject['menu_name'] = $_POST['menu_name'] ?? '';
  $subject['position'] = $_POST['position'] ?? '';
  $subject['visible'] = $_POST['visible'] ?? '';

  $result = update_subject($subject);
  
  if($result === true) {
    redirect_to(url_for('/staff/subjects/show.php?id=' . $id));
  } else {
    $errors = $result;
    //var_dump($errors);
  }

} else {

  $subject = find_subject_by_id($id);

  $subject_set = find_all_subjects();
  $subject_count = mysqli_num_rows($subject_set);
  mysqli_free_result($subject_set);
}
```

> Solution:


Move these code out of the bracket.

```php 
  $subject_set = find_all_subjects();
  $subject_count = mysqli_num_rows($subject_set);
  mysqli_free_result($subject_set);
```

```php 
} else {

  $subject = find_subject_by_id($id);

}

  $subject_set = find_all_subjects();
  $subject_count = mysqli_num_rows($subject_set);
  mysqli_free_result($subject_set);
```

# Problems with validation logic
### Surprisingly True
| Numbers| Meaning | Numbers  | Meaning |
| ------------- |:-------------:| -----:| -----:|
| 0 | == FALSE | "abc" | == TRUE |
| 4 | == TURE| 100 | == 100.00 |
| 0 | == NULL| 3 | == "3 dogs" |
| 0 | == "0" | "1" | == "01" |
| 0 | == ""| "123" | == "   123"|
| 0 | == "a"| "123" | == "+123"|
| "" | == NULL| 100 | == "1e2" |
### Type Juggling During Comparisons
* String vs. null: converts null to ""
* Boolean vs. other: converts other to boolean
* Number vs. other: converts other to number

echo 0 == FALSE ? 'true' : 'false';
// true
echo 0 === FALSE ? 'TRUE' : 'false';
// false
``` php
function has_string($value, $required_string) {
  return strpos($value, $required_string) !== false;
}

strpos('abcde', 'a') // strpos return the position of a string inside another string
// 0

strpos('abcde', 'a') == false
// true

strpos('abcde', 'a') === false
// false
### Surprisingly Empty
* ""
*  0
* "0"
* null
* false
* array()
```
### Be careful with basic operators
<, <=, >, >=
&&, ||

* Be careful with regular expression.
* Symbolic language is powerful, but easy to make mistake.
* Easy to overlook rare cases.

Tutorial: "Learning Regular Expressions"
# Challenge: Validations

# Solution: Validations