## Block vs. inline display
### Block Elements
* Height = content
* Width = 100% of container
* Elements start on a new line
* Block elements can wrap other block and inline elements
* Examples: <div> <p> <h1>
### Inline elements
* Height and width = content
* Elements align left, in a line.
* Inline elements can only nest other inline elements(except <a> tags in HTML5).
* Examples: `a`, `span`, `strong`
Reference:

https://developer.mozilla.org/en-US/docs/Web/CSS/display
### Browser Developer Tools
Modern web browsers include integrated developer tools, which allow you to inspect any webpage and test your front-end code.

## The box model
* Width and height: sets specific size for the content box
* Padding: space inside of the element
* Margin: space outside of the element
* Border: displays between the padding and margin
### Length Values
* Measurement units are used with many properties, such as font-size, line, height, and the box model properties.
* Pixels (px) are fixed sizing and offer more control.
* Percentages(%) are used to size elements relative to the containing element.
### Height and Width
The width and height properties are used to change the default size of block and inline elements.
``` css
/* inline-element */
span {
  width: 100px;
  height: 100px;
  display: block;
  /* OR */
  display: inline-block;
}
```
* Inline elements require the display property.
``` css
/* Block element */
div {
  width: 100px;
  height: 100px;
}
```
* Padding is used to adjust the space inside of the element.
### Height and Width
Padding is used to adjust the space inside of the element.
``` css
/* longhand */
padding-top: 2px;
padding-right: 2px;
padding-bottom: 2px;
padding-left: 2px;

/* shorthand */
padding: 2px 2px 2px 2px; /* top right Botton left */

```
The shorthand syntax can use 1-4 values.

`padding: 2px;` same on all sides 

`padding: 2px 10px;` top & bottom, right & left

`padding: 2px 10px 5px` top, right & left, bottom

`padding: 2px 10px 5px 2px` top, right, bottom, left

You can mix also different types of length values.

`padding: 10px 2%;` top & bottom, right & left.

### Margin
Margin adjusts the space around/outside of an element.
``` css
/* longhand */
margin-top: 2px;
margin-right: 2px;
margin-bottom: 2px;
margin-left: 2px;

/* shorthand */
margin: 2px 2px 2px 2px; /* top right Botton left */

```

### Border
The border property displays between the margin and padding.
``` css
/* longhand */
border-width: 2px;
border-style: solid;
border-color: red;

/* shorthand */
border: 2px solid red; /* width, style,color */
```
Border
Add a border style to a specific side using the longhand or shorthand syntax
``` css
/* longhand */
border-top-width: 2px;
border-top-style: solid;
border-top-color: red;

/* shorthand */
border-top: 2px solid red; /* width, style, color*/
```
``` css
p  {
  background: lightgreen;
  padding: 10px;
  margin: 10px;
  border: 2px solid black;
}
a {
  background: yellow;
  padding: 10px;
  margin:10px;
  display: inline-block;
  border: 2px solid black;
}
```
## Margin and page layouts
* By default, block elements stack on top of each other.
* Negative margin values are used to move elements outside of the stacking position
Margin and Auto-Align
* Use margin to centre align content blocks
``` css
div {
  width: 950px;
  margin: 0 auto;
}
```

``` php
<section class="work">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Iusto molestias excepturi provident. Cum iure quidem, unde laboriosam, aut nisi officia quasi atque itaque quos ducimus necessitatibus labore voluptatum dignissimos harum.</p>
</section>
```

``` css
.work {
  background: lightblue;
  width: 300px;
  margin: 0 auto; /* the text block stay in middle */
}
```
Create a container for just the content
``` php
<section class="work">
  <div class="content-wrap"> <!-- new content wrap div -->>
    <h2>Work Experience</h2>
    ...
  </div> <!-- close content-wrap div -->
</section>
```
``` css
.content-wrap {
  width: 950px;
  margin: 0 auto;
}
```

## Practicing layouts

## Practicing with padding and spacing

## Floats
Floats must be cleared to return to the natural page flow.
### Default Document Page Flow
``` css
<div class="parent">
  <p>Block element 1.</p>
  <p>Block element 2. Inline element <span>here</span>.</p>
  <p>Block element 3.</p>
</div>
```
The above HTML example render as:
``` html
Block element 1.
Block element 2. Inline element here.
Block element 3.
```
Floats must be cleared to return to the natural page flow.
https://jsfiddle.net/christinatruong/a4qdvev5/
``` css
<img src="http://unsplash.it/100" alt="floated image">

img {
  float: left;
}
h1 {
  clear: both; /* clears any left or right float */
}
```

https://jsfiddle.net/christinatruong/a4qdvev5/

*Parent elements do not recognise the height of floated elements and will only wrap around conflated child elements.
* If all the elements with in the parent are floated, the height of the parent container will collapse.
* Any elements following the collapsed container will not recognise the floated elements either.
* When there are no elements to apply a clear to , the parent element will need to self-clear.
### Self-Clearing Floats: Overflow
Use the overflow: auto or overflow: hidden.
``` 
<div class="parent">
  <div class="floated"> floated element </div>
  <div class="floated"> floated element </div>
</div>
```
``` css
.floated {
  float: left;
}

.parent {
  overflow: hidden;
  /* OR */
  overflow: auto;
}
```
https://jsfiddle.net/christinatruong/bo0njjsL/
### Self-Clearing Floats: "Clearfix" Hack
CSS snippet added to the parent of floated elements
``` css
.clearfix: after {
  content: "";
  display: table;
  clear: both;
}
```
``` html
<div class="parent clearfix">
  <p>floated element</p>
  <p>floated element</p>
</div>
```
https://css-tricks.com/snippets/css/clear-fix

https://caniuse.com (Checking browser support for new CSS proeprties)

## Practicing with floats
Free online photo editor
http://pixlr.com/editor

## The box model flx
### Floating Images and Text
* If the text is longer than the image, the text will flow underneath.
* You need to create a container to group the text content to keep it form flowing underneath.
### The Box Model
* The width, height, padding, and border all contribute to the total size of an element.
* Margin adds space around the element but does not affect the size.
### box-sizing: content-box
### The Box Model Fix
Add this code snippet to your projects
``` css
/* border box fix */
html {
  box-sizing: border-box;
}
*, *:before, *:after {
  box-sizing: inherit;
}

```
https://jsfiddle.net/christinatruong/b7nor74f/

https://www.paulirish.com/2012/box-sizing-border-box-ftw/
## Practicing with columns

## Conclusion


### Choose One Option
* Float, display, and position can't be used together on the same element.
* If using position, then float is ignored.
* If using float, then display is ignored.