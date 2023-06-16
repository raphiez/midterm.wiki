# 4.0 Basics of JavaScript
JavaScript is a high-level, interpreted programming language primarily used for adding interactivity and dynamic behavior to webpages. It runs on the client-side (in the browser) and can manipulate HTML, CSS, and respond to user actions.

## 4.1 Implementing JavaScript to HTML
JavaScript code can be included in an HTML file by using the `<script>` tag. You can place the `<script>` tag either in the `<head>` section or just before the closing `</body>` tag to ensure the HTML content is loaded before executing the JavaScript code.

    <!DOCTYPE html>
    <html>
      <head>
        <title>Page Title</title>
        <script>
          // JavaScript code goes here
        </script>
      </head>
      <body>
        <!-- HTML content -->
      </body>
    </html>

## 4.2 Variables and Data Types
In JavaScript, you can declare variables using the var, let, or const keyword. JavaScript has several built-in data types, including:
* Number: for numeric values.
* String: for textual data.
* Boolean: for representing true or false.
* Array: for storing multiple values in an ordered list.
* Object: for creating custom data structures.

## 4.3 Operators
JavaScript supports a variety of operators, including arithmetic operators (+, -, *, /), assignment operators (=, +=, -=, etc.), comparison operators (==, !=, ===, !==, etc.), and logical operators (&&, ||, !).

## 4.4 Functions
Functions are blocks of reusable code that perform a specific task. They are defined using the function keyword, followed by a name and a pair of parentheses. Functions can accept parameters and return values.

    function sayHello(name) {
      console.log("Hello, " + name + "!");
    }

    sayHello("John"); // Output: Hello, John!

## 4.5 External JavaScript
JavaScript code can also be stored in external files with a .js extension and included in HTML using the `<script>` tag's src attribute. This promotes code reusability and separation of concerns.