## The public context
### Public
## Skip hidden subjects and pages
* Staff can edit content (CRUD)
* Public can only read content
* Staff shows all subjects and pages
* Public shows only visible subjects and pages
* Staff shows content in raw form
* Public shows content in finished form
* Staff can preview not yet visible pages
* Public cannot preview not yet visible pages
### The Public Context
* `find_all_visible_subjects()`
OR
* find_all_subjects() and skip not visible
* find_all_subjects($visible=false)
* find_all_subjects($options=[])
### query_functions.php

## Use an option for conditional code
``` php
  function find_all_subjects($options=[]) {
    global $db;

    $visible = $options['visible'] ?? false; //if not use false

    $sql = "SELECT * FROM subjects ";
    if($visible) {
      $sql .= "WHERE visible = true ";
    }
    $sql .= "ORDER BY position ASC";
    //echo $sql;
    $result = mysqli_query($db, $sql);
    confirm_result_set($result);
    return $result;
  }
```
``` php
  function find_pages_by_subject_id($subject_id, $options=[]) {
    global $db;

    $visible = $options['visible'] ?? false;

    $sql = "SELECT * FROM pages ";
    $sql .= "WHERE subject_id='" . db_escape($db, $subject_id) . "' ";
    if($visible) {
      $sql .= "AND visible = true ";
    }
    $sql .= "ORDER BY position ASC";
    $result = mysqli_query($db, $sql);
    confirm_result_set($result);
    return $result;
  }
```
### public_navigation.php
``` php
<?php
  // Default values to prevent errors
  $page_id = $page_id ?? '';
  $subject_id = $subject_id ?? '';
?>

<navigation>
  <?php $nav_subjects = find_all_subjects(['visible' => true]); ?>
  <ul class="subjects">
    <?php while($nav_subject = mysqli_fetch_assoc($nav_subjects)) { ?>
      <?php //if(!$nav_subject['visible']) { continue; } ?>
      <li class="<?php if($nav_subject['id'] == $subject_id) { echo 'selected'; } ?>">
        <a href="<?php echo url_for('index.php?subject_id=' . h(u($nav_subject['id']))); ?>">
          <?php echo h($nav_subject['menu_name']); ?>
        </a>

        <?php if($nav_subject['id'] == $subject_id) { ?>
          <?php $nav_pages = find_pages_by_subject_id($nav_subject['id'], ['visible' => true]); ?>
          <ul class="pages">
            <?php while($nav_page = mysqli_fetch_assoc($nav_pages)) { ?>
              <?php //if(!$nav_page['visible']) { continue; } ?>
              <li class="<?php if($nav_page['id'] == $page_id) { echo 'selected'; } ?>">
                <a href="<?php echo url_for('index.php?id=' . h(u($nav_page['id']))); ?>">
                  <?php echo h($nav_page['menu_name']); ?>
                </a>
              </li>
            <?php } // while $nav_pages ?>
          </ul>
          <?php mysqli_free_result($nav_pages); ?>
        <?php } // if($nav_subject['id'] == $subject_id) ?>

      </li>
    <?php } // while $nav_subjects ?>
  </ul>
  <?php mysqli_free_result($nav_subjects); ?>
</navigation>
```


## Insecure direct object reference

## Protect page visibility

## Allow HTML in dynamic content
* Symbolic language
* Markdown, https://daringfireball.net/projects/markdown
  (Search of Markdown and PHP)
* HTMLPurifier, http://htmlpurifier.org
* strip_tags($string, $allowable_tags='')
* nl2br($string) //converts all new lines in the text into HTML br tags
``` php
echo strip_tags($page['content']); //It removes all the tags. Only plain text displayed, and don't have any formatting.

echo nl2br(strip_tags($page['content'])); //Having new lines.
```

``` php
$allowed_tags =  '<div><img><h1><h2><p><br><strong><em><ul><li>';
echo strip_tags($page['content'], $allowed_tags);
```
## Challenge: Preview content
* Add preview link on /public/staff/pages/show.php
* Include URL parameter "preview=true"
* Opens /public/index.php in a new window
* When previewing, does not check for page visibility
* Will confirm user's login status later
## Solution: Preview content
### show.php
``` php
    <div class="actions">
      <a class="action" href="<?php echo url_for('/index.php?id=' . h(u($page['id'])) . '&preview=true'); ?>" target="_blank">Preview</a> //target="_blank" is to open another page
    </div>
```

### index.php
``` php
$preview = false;
if(isset($_GET['preview'])) {
  // previewing should require admin to be logged in
  $preview = $_GET['preview'] == 'true' ? true : false;
}
$visible = !$preview;
```