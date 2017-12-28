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
## Unset cookie values

## Work with sessions

## Set and read session values

## Challenge: Status messages

## Solution: Status messages