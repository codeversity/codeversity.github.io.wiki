# Introduction to HTML
**HTML** or **HyperText Markup Language** is a language used to construct web pages. As the name suggests, it is a markup language and therefore isn't a proper programming language. Web pages are usually built using also CSS for styling of the pages and JavaScript for functionality, but this tutorial focuses primarily on HTML, as it is the basis of all web pages. There are separate tutorials for CSS and JavaScript.

Even though the web developer of today might never use pure HTML in their work, instead relying on the more modern and advanced JavaScript frameworks, it is still important to understand how HTML works, as pure HTML is the deepest building block for web pages.
# Getting Started
Setting up a working HTML document is actually very easy! Let's set you up so you can quickly test all the new things you learn throughout this tutorial.
## Text Editor
To start, you need a text editor. Technically any text editor (yes, even Notepad) is fine, but I recommend using Visual Studio Code. It is a lightweight but extremely powerful text editor that comes with a plethora of tools at your convenience, including auto-completion and syntax highlighting. You can even download additional extensions to aid you even more. Installation of VS Code is easy and effortless and requires no additional installs.
## Setting up your first web page
To start working with HTML, simply make a new folder for your pages, and open this folder in VS Code by right-clicking on empty space inside of the folder. Inside VS Code, you can navigate to the right to the explorer, and right-click on it to create a new file. Name this "index.html". Add the following text in there:
```html
<h1>Hello world!</h1>
```
Now, you can navigate back to your Windows Explorer, and right-click on your newly made HTML file. Open it in your browser, and voila! You've made your first webpage! Technically your webpage isn't actually in the web though, as you might guess. If you look at the URL, you can see that instead of pointing to a web URL, it points to a file in your system. HTML is convenient in the sense that your page doesn't actually have to be hosted somewhere for you to see what it looks like. However, there is an even more convenient way of checking out your HTML files locally.
## Live Server Extension for VS Code
---

# Structure of an HTML document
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
## !DOCTYPE declaration
At the very top of the HTML Document, you can see the following line: `<!DOCTYPE html>`. This is an important line that tells your browser what type of file it's looking at. For regular HTML, the doctype is always "html", but it's still important to remember to add this line to your document, as browsers might not render your page properly without it. There are other types of documents that are similar to HTML, such as XHTML (in which case the doctype would be different), but we will not be diving into those in this tutorial.
## Head tag
The head tag contains information about the page that isn't a part of the actual structure of the page. In our example code, the title of our webpage is given. You would see this title in the tab that your page is opened in. The head can also contain other information, such as the character set used on the page, links to other files, styling of the page etc.
## Body tag
The body contains the actual elements that will be visible to users, such as text, buttons and images. In the example, the body contains two elements: a "h1" element which stands for "Header 1" and portrays large text, and a "p" element which stands for "Paragraph" and portrays a regular block of text.
# Text Elements
