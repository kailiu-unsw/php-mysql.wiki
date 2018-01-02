## User authentication overview
* Password-protected areas are common in most web apps.
* Learning best practices avoids costly mistakes.
* Development choices and security concerns are intertwined topics.
### Ticket Analogy
* Purchase tickets for a concert / Admin creates a use
* Present ID at the gate / User logs in via a login form
* Get hand stamp and enter concert / User is authenticated and given access
* Show hand stamp, avoid line, and reenter / User requests additional password-protected pages
* Wash away hand-stamp /User logs out
### User Authentication
* Admin creates a user in the database.
* Password is encrypted before user is stored.
* User logs in via a login form.
* Application searches for the username in the database.
* If the username is found, it encrypts the form password and compares it with the encrypted stored password.
* If the password match, then it sets a value in the session to the user ID and redirects to a post-login page.
* User requests additional password-protected pages.
* Application checks the session data for the user ID.
* If present, it returns the requested page.
* If absent, it redirects to the login form.
* User logs out.
* User ID stored in session is removed.
## Create admins tables
``` sql
CREATE TABLE admins (
  id INT(11) NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(255),
  last_name VARCHAR(255),
  email VARCHAR(255),
  username VARCHAR(255),
  hashed_password VARCHAR(255),
  PRIMARY KEY (id)
);

ALTER TABLE admins ADD INDEX index_username (username);
```
## Challenge: Build admin management
### Admin CRUD
* /staff/admins/index.php
* /staff/admins/show.php
* /staff/admins/new.php
* /staff/admins/edit.php
* /staff/admins/delete.php
### Admin Queries
* find_all_admins()
* insert_admin($admin)
* insert_admin($admin)
* update_admin($admin)
* delete_admin($admin)


* First name: 2-255 characters
* Last name: 2-255 characters
* Email: not blank, max. 255 chatacters, valid format
* Username: 8-255 characters, unique
* Password: 12+ characters
* Password: 1 uppercase, 1 lowercase, 1 number, 1 symbol
* Confirm password: not blank, matches password
## Solution: Build admin management
## PHP password functions
### Encrypting Passwords
* Never store passwords in plain text
* Users reuse passwords
* Use one-way encryption
* Same inputs + same hashing algorithm = same output
* Encrypts the actual password, and then stores it.
* Encrypts the attempted password and then compares it to the stored password.

## Authenticate user access
### auth_functions.php (/globe_bank/private)
``` php
<?php

  // Performs all actions necessary to log in an admin
  function log_in_admin($admin) {
  // Renerating the ID protects the admin from session fixation.
    session_regenerate_id();
    $_SESSION['admin_id'] = $admin['id'];
    $_SESSION['last_login'] = time();
    return true;
  } 
?>
```
### login.php
``` php
if(is_post_request()) {

  $username = $_POST['username'] ?? '';
  $password = $_POST['password'] ?? '';

  if (is_blank($username)) {
      $errors[] = "Username cannot be blank.";
  }
  if (is_blank($password)) {
      $errors[] = "Password cannot be blank.";
  }

  // if there were no errors, try to login.
  if(empty($errors)) {
    $login_failure_msg = "Log in was unsuccessful.";
    $admin = find_admin_by_username($username);
    if($admin) {
      // Using one variable ensures that msg is the same
      if(password_verify($password, $admin['hashed_password'])){
        // password matches
        log_in_admin($admin);
        redirect_to(url_for('/staff/index.php'));
      } else {
        // user name found but password does not match
        $errors[] = $login_failure_msg;
      }
    } else {
      // no username found
      $errors[] = $login_failure_msg;
    }
  }

}
```
## Require authorisation
> The staff and pages still could be view at this moment, and we just done a redirect. In this session, we would all administrator to access the pages only after login.
### index.php(/globe_bank /public/staff/)
``` php
<?php require_login(); ?>
```
> Add this line to every webpage you don't want others to see without logging in.
### auth_functions.php
``` php
// is_logged_in() contains all the logic for determining if a
// request should be considered a "logged in" request or not.
// It is the core of require_login() but it can also be called
// on its own in other contexts (e.g. display one link if an admin
// is logged in and display another link if they are not)
function is_logged_in() {
  // Having a admin_id in the session serves a dual-purpose:
  // - Its presence indicates the admin is logged in.
  // - Its value tells which admin for looking up their record.
  return isset($_SESSION['admin_id']);
}

// Call require_login() at the top of any page which needs to
// require a valid login before granting acccess to the page.
function require_login() {
  if(!is_logged_in()) {
    redirect_to(url_for('/staff/login.php'));
  } else {
    // Do nothing, let the rest of the page proceed
  }
}
```
## Log out a user
### logout.php
```php
// Performs all actions necessary to log out an admin
function log_out_admin() {
  unset($_SESSION['admin_id']);
  unset($_SESSION['last_login']);
  unset($_SESSION['username']);
  // session_destroy(); // optional: destroys the whole session
  return true;
}
```
> We use `unset($_SESSION['admin_id']);` to determine if a user is authorised or not.
## Optional password updating
Before
``` php
function validate_admin($admin)
```
After
``` php
  function validate_admin($admin, $options=[]) {

    $password_required = $options['password_required'] ?? true;
```
Before
``` php
      if(is_blank($admin['password'])) {
        $errors[] = "Password cannot be blank.";
      } elseif (!has_length($admin['password'], array('min' => 12))) {
        $errors[] = "Password must contain 12 or more characters";
      } elseif (!preg_match('/[A-Z]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 uppercase letter";
      } elseif (!preg_match('/[a-z]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 lowercase letter";
      } elseif (!preg_match('/[0-9]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 number";
      } elseif (!preg_match('/[^A-Za-z0-9\s]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 symbol";
        if(is_blank($admin['confirm_password'])) {
          $errors[] = "Confirm password cannot be blank.";
        } elseif ($admin['password'] !== $admin['confirm_password']) {
          $errors[] = "Password and confirm password must match.";
        }
```
After
``` php
    if($password_required) {
      if(is_blank($admin['password'])) {
        $errors[] = "Password cannot be blank.";
      } elseif (!has_length($admin['password'], array('min' => 12))) {
        $errors[] = "Password must contain 12 or more characters";
      } elseif (!preg_match('/[A-Z]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 uppercase letter";
      } elseif (!preg_match('/[a-z]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 lowercase letter";
      } elseif (!preg_match('/[0-9]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 number";
      } elseif (!preg_match('/[^A-Za-z0-9\s]/', $admin['password'])) {
        $errors[] = "Password must contain at least 1 symbol";
        if(is_blank($admin['confirm_password'])) {
          $errors[] = "Confirm password cannot be blank.";
        } elseif ($admin['password'] !== $admin['confirm_password']) {
          $errors[] = "Password and confirm password must match.";
        }
      }
    }
      return $errors;
```
Function `function update_admin($admin)` add
``` php
    $password_sent = !is_blank($admin['password']);
    $errors = validate_admin($admin, ['password_required' => $password_sent]);
```
Before
``` php
$sql .= "hashed_password='" . db_escape($db, $hashed_password) . "',";
```
After
``` php
    if($password_sent) {
      $sql .= "hashed_password='" . db_escape($db, $hashed_password) . "',";
    }
```
## Authorised previewing
### index.php
``` php
  $preview = $_GET['preview'] == 'true' && is_logged_in() ? true : false;
```