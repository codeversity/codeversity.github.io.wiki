# Introduction to HTML
**HTML** or **HyperText Markup Language** is a language used to construct web pages. As the name suggests, it is a markup language and therefore isn't a proper programming language. Web pages are usually built using also CSS for styling of the pages and JavaScript for functionality, but this tutorial focuses primarily on HTML, as it is the basis of all web pages. There are separate tutorials for CSS and JavaScript.

Even though the web developer of today might never use pure HTML in their work, instead relying on the more modern and advanced JavaScript frameworks, it is still important to understand how HTML works, as pure HTML is the deepest building block for web pages.
## Structure of an HTML document
Here is an example HTML document:
```html
<!DOCTYPE html>
<html>
<head>
  <title>Page Title</title>
</head>
<body>
  <h1>This is HTML</h1>
  <p>Some text here! <br /> More here!</p>
</body>
</html>
``` 
Every building block in an HTML document is denoted with **tags**. For example, the <html> tag surrounds the entire document. The <html> tag at the second line is the **opening tag**, while the </html> at the very end of the document is the **closing tag**. You can differentiate the two from the slash (/) sign at the start of the closing tag. Every element needs an opening tag and a closing tag, and everything in between these two tags is inside of that element, or in other words, the children of that element.

Note that inside of the "p"-element (paragraph element), there is a "\<br />" (line break) tag. Some tags can have nothing inside of them, and they are denoted by having the slash inside of the opening tag, but at the end instead of at the beginning. Effectively, this tag is opened and closed at the same spot.
