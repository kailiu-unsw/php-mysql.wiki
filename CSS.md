### External CSS
* A separate CSS file with a `.css` file extension
* Always referenced within the <head>
* Use the <link> and two attributes, `rel` and `href`
``` css
<link rel="stylesheet" href="style.css"> //HTML5
```
In the older version of HTML,
``` css
<link rel="stylesheet" type="text/css" href"style.css"> //XHTML
```
### Inline CSS
* Inline CSS is added using the style attribute.
* Inline CSS take precedence over external CSS.
``` php
p {
  color: green;
}

<p>This text is green.</p>
<p>This text is green.</p>
<p style="color: blue;">This text is blue.</p>
```
### Internal CSS
* Internal CSS use the <style> tag, included in the <head> element.
``` php
<head>
  <title>Page Title</title>
  <style>
    p {
      color: blue;
    }
  </style>
</head>
```
* Internal CSS will take precedence, only if it's added after the external stylesheet.
``` php
<head>
  <link rel="stylesheet" href="external.css">
  <style>
    p {
      color: blue;
    }
  </style>
</head>
```