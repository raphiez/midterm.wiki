# Basics of HTML
HTML stands for HyperText-Markup-Language. It is the standard markup language used to structure and present content on the web. In this chapter. we'll talk about the basic knowledge to HTML, the structure of HTML, as well as the HTML tags you need to know. 
## 2.1 HTML Structure
The structure of HTML is mainly composed of the document type declaration <!DOCTYPE>, the <html> element, the <head> element, and lastly <body> element.
They all come together like this:
`
<!DOCTYPE html>
  <html>
    <head>
    </head>

    <body>
      <!DOCTYPE html>
  <html>
    <head>
      <title>Title of the document</title>
    </head>

    <body>
      The content of the document......
    </body>
  </html>
    </body>
  </html>
`
You can include the language of the website in the [html] element:
`<html lang="en">
...
</html>`
The <head> element is a container for metadata (data about data) and is placed between the <html> tag and the <body> tag.
The following elements can go inside the <head> element:
* <title>
* <style>
* <base>
* <link>
* <meta>
* <script>
* <noscript>
For example:
`
<head>
  <style> 
    h1 {color:red;}
    p {color:blue;}
  </style>
</head>
`
Last, the The <body> tag defines the document's body as it contains all the contents such as headings, paragraphs, images, hyperlinks, tables, lists, etc.
`<body>
  <h1>This is a heading</h1>
  <p>This is a paragraph</p>
</body>`