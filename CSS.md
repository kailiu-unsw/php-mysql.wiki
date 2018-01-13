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
### CSS: Cascading Style Sheets
* Different language from HTML
* Stylesheet language with its own syntax rules
* Used to separate presentation(CSS) from content (HTML)
* Replace old, deprecated HTML presentational tags (i.e., <blink> and <center>)
``` css
p {
  
}
```
**Selectors** determine which HTML element to apply styles to.

**Declaration blocks** consists of one or more styles rules, enclosed in curly braces **{}**.

**Declarations** are style rules, written in _property_:value; pairs.
``` css
font-size:
color:
```
**Properties** determine the _type_ of style.

**Values** are specific to the property and vary depending on the property type.


``` css
body {
  bockground: lightblue;
}
```
body is the selector.

background is the property.

lightblue is the value.

> Resources:
https://tympanus.net/codrops/ 
 https://developer.mozilla.org/en-US/

## Applying CSS to HTML Elements

### Type Selector
* Type selectors match the HTML by using the element name
``` css
h1 {
  color: blue;
}
```
Apply style to all h1 elements.
### Class and ID attributes are used to attach extra information to HTML elements.
``` css
<tag attribute="value"></tag>
<p class="example"></p>
<div id="example"></div>
```
### Class Selector
* You define the value.
* The same class can be used multiple times per page.
* The class value is the selector, starting with a period.
``` php
<p class="highlighted">I want to highlight this.</p>
<p> This is not highlighted.</p>
```

``` css
.highlighted
  background: yellow;
```
ID Selector
* You define the value
* IDs can only be used once per page.
* The value is the selector starting with a # symbol.
``` php
<p id="highlighted">This paragraph is highlighted.</p>
<p>This paragraph is not highlighted.</p>

```
``` css
#highlighted {
  background: yellow;
}
```
## Multiple Classes
* Separate multiple classes with a space
* Apply different styles to each class, separately.
* Combine classes, with no space to select both.
``` css
<div class="style name"></div>

.style {
  color: blue;
}
.name {
  font-size: 16px;
}
.style.name {
  background: green;
}
```

## Pseudo-class selectors
### Descendent Selectors
Use multiple selectors, separated by a space, to match the descendant elements
``` css
<p> Paragraph with a <a href="#placeholder">link</a>.</p>
p a {
  /* will only select links inside of a paragraph */
}
```
You can use more than two selectors.
``` php
<section>
  <p>Paragraph with a <a href="#">link</a>.</p>
  <a href="#placeholder">Just a link</a>
</section>
```
``` css
section p a {
  color: red;
}
```