## Work with cookies
### Cookie
A small string of data stored by the user's web browser.
* Cookies are stored by website domain (or subdomain).
* Cookies are sent with every request to the website.
* Cookies have a maximum size of 4K (~4,000 characters .).
* Cookies can be viewed, edited, or deleted by the user.
### Work with Cookies
* Cookies are set and sent in the headers.
* Headers are sent before any page data.
* Cookies must be set before any output, unless output buffering has been turned on.
## Set and read cookie values
```setcookie ($name, $value, $expire)```
``` php
setcookie(
  $name,
  $value,
  $expire,
  $path,
  $domain,
  $secure,
  $httponly
);
```
`$expires = time() + 60*60*24*14` Time is a function to calculate the time since linux.


`setcookie('lang', 'English', $expire)`;
``` php 
setcookie(
  'lang',
  'English',
  '$expires',
  '/',
  'mystic.com',
  false,
  true.
);
```

`$lang = $_COOKIE['lang']`;
``` cookies
$lang = isset($_COOKIE['lang']) ? $_COOKIE['lang'] : '';
$lang = $_COOKIE['lang'] ?? '';
```
### language.php
```php
<?php require_once('../private/initialize.php'); ?>

<?php

if(is_post_request()) {
  // Form was submitted
  $language = $_POST['language'] ?? 'Any';
  $expire = time() + 60*60*24*365;
  setcookie('language', $language, $expire);

} else {
  // Read the stored value (if any)
  $language = $_COOKIE['language'] ?? 'Any';
}

?>

<?php include(SHARED_PATH . '/public_header.php'); ?>

<div id="main">

  <?php include(SHARED_PATH . '/public_navigation.php'); ?>

  <div id="page">

    <div id="content">
      <h1>Set Language Preference</h1>

      <p>The currently selected language is: <?php echo $language; ?></p>

      <form action="<?php echo url_for('/language.php'); ?>" method="post">

        <select name="language">
          <?php
            $language_choices = ['Any', 'English', 'Spanish', 'French', 'German'];
            foreach($language_choices as $language_choice) {
              echo "<option value=\"{$language_choice}\"";
              if($language == $language_choice) {
                echo " selected";
              }
              echo ">{$language_choice}</option>";
            }
          ?>
        </select><br />
        <br />
        <input type="submit" value="Set Preference" />
      </form>
    </div>

  </div>

</div>

<?php include(SHARED_PATH . '/public_footer.php'); ?>
```
## Unset cookie values
```
// Wrong
  unset($_COOKIE["admin_id"]);
// Right: set value to false
  setcookie($name, false);
// Right: expire 1 hour ago
  setcookie($name, $value, (time() - 3600);
```
* Avoid boolean values when setting cookies.
* Use "0" for false and "1" for true instead.
* Cookies can only be deleted with the same options as used for setting the cookie.

## Work with sessions
* Store data in a session file
* Store the reference identifier for the session file in a cookie
* Retrieval of the session file handled by PHP
### Benefits of Sessions
* More storage
* Smaller request sizes
* Conceals data values
* More secure and less hackable
### Pitfalls of Sessions
* Slower to access
* Expire when browser is closed
* Accumulate session files
### Common uses for sessions
* Frequently referred to datas
* User authentication
* Storing data during a redirect
### Starting Sessions
* Configure sessions in php.ini file
* http://php.net/manual/en/session.configuration.php
* Can configure session cookie options
* Sessions are turned off by default
* session_start($options)

## Set and read session values
``` php
$_SESSION['lang'] = 'English';
$lang = $_SESSION['lang'];

$lang = isset($_SESSION['lang']) ? $_SESSION['lang'] : ' ';
$lang = $_SESSION['lang'] ?? ''; // PHP > 7.0 

unset($_SESSION['lang']);
```
## Challenge: Status messages
* /staff/subjects and /staff/pages
* new.php, edit.php, delete.php
* Store a status message in the session before a redirect.
* "The subject was created successfully"
* All staff area pages can display status messages.
* Delete the status message from the session after retrieval.

## Solution: Status messages
### delete.php, edit.php, new.php (Subject and Pages)
``` php
$_SESSION['message'] = 'The subject was deleted successfully.';
$_SESSION['message'] = 'The subject was updated successfully.';
$_SESSION['message'] = 'The subject was created successfully.';
```
### functions.php
``` php
function get_and_clear_session_message() {
  if(isset($_SESSION['message']) && $_SESSION['message'] != '') {
    $msg = $_SESSION['message'];
    unset($_SESSION['message']);
    return $msg;
  }
}

function display_session_message() {
  $msg = get_and_clear_session_message();
  if(!is_blank($msg)) {
    return '<div id="message">' . h($msg) . '</div>';
  }
}
```

### staff_header.php
``` php
<?php echo display_session_message(); ?>
```

### staff.css
``` css
#message {
  color: #0055DD;
  background: white;
  border: 2px solid #0055DD;
  padding: 1em 15px;
  margin: 1em 30px;
  width: 890px;
}
```