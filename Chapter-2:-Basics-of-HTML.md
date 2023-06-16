# 2.0 Basics of HTML
HTML stands for HyperText-Markup-Language. It is the standard markup language used to structure and present content on the web. In this chapter. we'll talk about the basic knowledge to HTML, the structure of HTML, as well as the HTML tags you need to know. 
The structure of HTML is mainly composed of the document type declaration [!DOCTYPE], the [html] element, the [head] element, and lastly [body] element.
They all come together like this:
    <!DOCTYPE html>

    <html>
      <head>
      </head>

      <body> 
      </body>
    </html>

## 2.1 HTML element
You can include the language of the website in the [html] element:
<!DOCTYPE html>
    <html lang="en">
      ...
    </html>

## 2.2 HEAD element
The [head] element is a container for metadata (data about data) and is placed between the [html] tag and the [body] tag.
The following elements can go inside the [head] element:
* title
* style
* base
* link
* meta
* script
* noscript
<!DOCTYPE html>
    <head>

      <style> 
        h1 {color:red;}
        p {color:blue;}
      </style>

    </head>

## 2.3 BODY element
Last, the The [body] tag defines the document's body as it contains all the contents such as headings, paragraphs, images, hyperlinks, tables, lists, etc.
<!DOCTYPE html>
    <body>
      <h1>This is a heading</h1>
      <p>This is a paragraph</p>
    </body>