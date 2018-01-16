## Web-safe fonts and the font-family property
### Typography
* **Typography**: the study of the design and use of type for communication
* **Typeface**: a set of fonts, designed with common characteristics and composed of glyphs
* **Font**: individual files that are part of a typeface
### Serif and Sans Serif Typefaces
* Serif typefaces have small decorative lines

  * Georgia, Rockwell, Times New Roman

* Sans serif typefaces have no decorative lines.

  * Verdana, Arial, Helvetica

### Script and Decorative Typeface
* Script typefaces have a hand-lettered look.
  *  Cookie, Brush Script m7, Marck Script
* Decorative typefaces are distinct and ornamental.
  * Lobster, Papyrus, Copperplate

### Monospace Typeface
* In monospace typeface, each character uses the same amount of horizontal space.
  * Courier New, Lucida Console, Consolas
### Typefaces and CSS
* Use font-family to set the typeface
* Recommended to add single or double quotes around font families with spaces in their names.
``` css
body {
  font-family: 'Helvetica Neue';
}
body {
  font-family: "Helvetica Neue";
}
```
### Web-Safe Fonts
* Fonts that are commonly preinstalled on computers or devices include Arial and Times New Roman.
* Fonts may vary among operating systems.
### Using a Font Stack
h2 {
  font-family: 'Helvetica Neue', Arial, sans-serif;
}
1. Choose similar fonts
1. Use commas to separate each option
1. Use a generic font family as the last option
1. Always declare generic fonts without quotes
### Generic Font Options
* Serif(serif fonts)
* San serif(sans serif fonts)
* Cursive (script or decorative fonts)
* Fantasy (decorative fonts)
* Monospace (monospace fonts)
## Web fonts and Google fonts
### Web-Safe Fonts
* Commonly preinstalled on devices and computers
* Limited options
* Have no control over what users have installed
### Web Fonts
* Not required to be installed on devices and computers
* Two methods for usage (internal or external source)
### Internal Font Source
* Downloaded font files
* Included in your project files like other files (CSS files, images, HTML files, etc.)
* Declare and link to font files using @font-face
### @font-face
Used to set the font name and link to the font files
``` css
@ font-face {
  font-family:'Museo Sans';
  src: url(museo-sans.ttf);
}
```
``` css
body {
  font-family: 'Museo Sans', Arial, sans-serif;
}
```
### Navigating File Directories
index.html -> style.css

`<link rel="stylesheet" href="css/styles.css">`

index.html -> profile.png

`<img src="images/profile.png">`

### Navigating File Directories
``` css
@ font-face {
  font-family: 'Museo Sans';
  src: url(../fonts/museo-sans.ttf)
}
```
### @font-face
Different browsers support different file formats. The WOFF and WOFF2 formats are supported by modern browsers.
``` css 
@font-face {
  font-family: 'MuseoSans';
  src: url('../fonts/museo-sans.woff2') format('woff'),
       url('../fonts/museo-sans.woff') format('woff');
}
```
You should list multiple file formats, separated by a comma.
### External Font Source
* Third-party online services (Typekit, Google Fonts, etc.)
* No need to download any files
* Link directly to CSS and font files hosted online

## The font-size property
* There are different units for specifying the font size.
* Relative values are calculated based on the nearest ancestor element.
* Absolute values are not affected by ancestor elements.
### Font Size: px
* Measure screens in pixels
* Absolute value; great for accuracy
* Use whole numbers and avoid decimals
* Browser default = 16px
### Font Size: em
* Named after the letter "m"
* Relative unit
* 1 em = inherited font-size
* If no font-size is declared, 1em
### Font Size: rem (IE 8 Does not support)
* Newer unit, which is similar to "em"
* If no font-size is declared, 1rem = 1em = default = 16px
* Relative unit but only to the **root element** (HTML)
* Gives you the same flexibility as "em" with a more straightforward approach 
``` css
html {
  font-size: 30px; // It is always relative to HTML
}
div {
  font-size: 20px;
}
p {
  font-size: 1rem;
}
```
## Practicing with web fonts and font-size

## The font-style and font-weight properties
### font-weight
* Font-weight is the thickness or boldness of typefaces.
* Number values are 100, 200, 300, 400, 500, 600, 700, 800 and 900.
* Number values will map to the nearest typeface.
```css
h1 {
  font-weight: 400;
}
```
font-weight: Keywords

`normal = 400; bold=700 `

lighter and bolder - relative to the inherited font-weight
### font-style
* Used to add or remove an italic style
* Three values: italic, oblique, and normal
``` css
p {
  font-style: italic;
}
em {
  font-style: normal;
}
```
## The color, line-hight, and text properties.
The color property changes the text color and uses a variety of values.
``` css
h1 {
  color: black; /* keyword */
  color: #000000; /* hex code */
  color: rgb(0,0,0); /* rgb */was 
}
```
### line-height
* The line-height property sets the height of the space between two lines of text
* It is closely related to font-size
* It can use different value types: px, %, ems, rems, or unites.
### text-decoration
The text-decoration property can be used to remove or add an underline above, below, or through the text.
### text-transform
The **text-transform** property specifies the letter casing.
Text-Transform: Capitalize;
Text-Transform: UPPERCASE;
text-transform: lowercase;
text-transform: none;
### text-align
* The text-align property can be used to centre align text.
* You can add it to the HTML element itself or the parent element.
* This style is inherited by descendant elements.
``` css
h1, h2 {
  text-align: center;
}
header {
  text-align: center;
}
```