# 3.0 Basics of CSS
CSS (Cascading Style Sheets) is a language used to describe the style of web pages. CSS is used to describe the display mode, color, font, size, border, background and other style effects of web page elements. CSS and HTML do not have to be in the same folder to be together. You can have them in two separate documents. Doing this you can also reuse the CSS styles you have on other webpages.

## 3.1 CSS file types
There are 3 file types of CSS.
* Internal > the embedding of the style attribute to the head element
* External > using a different file for the CSS and linking it to the HTML file
* and Inline > the embedding of the style attribute to the html element

## 3.2 Selectors
CSS selectors determine which elements are targeted by the styles. Selectors can be combined to create more specific targeting. CSS follows a specificity hierarchy, where more specific selectors override less specific ones. Here are a few commonly used selectors:
* Element Selector: Selects elements based on their tag name. For example, p selects all p elements.
* Class Selector: Selects elements based on the value of their class attribute. For example, .my-class selects elements with class="my-class".
* ID Selector: Selects an element based on its unique id attribute. For example, #my-id selects an element with id="my-id".
* Attribute Selector: Selects elements based on their attribute values. For example, [type="text"] selects elements with type="text".

## 3.3 CSS Properties and Values
CSS properties define the visual appearance and behavior of elements. Here are a few commonly used properties:
* color: Sets the text color.
* font-size: Sets the size of the font.
* background-color: Sets the background color.
* margin: Sets the margin around an element.
* padding: Sets the space between the content and the element's border.
* border: Sets the border style, width, and color.
* width: Sets the width of an element.
* height: Sets the height of an element.

Values are assigned to properties to specify how they should be applied. Examples of values include colors (e.g., red, #000000), sizes (e.g., 12px, 2em), and keywords (e.g., solid, left, center).

## 3.4 CSS Styling Techniques
CSS offers various styling techniques to enhance the visual appearance of elements, including:

* Color: Set text and background colors.
* Typography: Define fonts, font sizes, and text properties.
* Layout: Control positioning, float, and display of elements.
* Box Model: Set margins, padding, and border styles.
* Backgrounds: Specify background images and gradients.
* Transitions and Animations: Add smooth transitions and animations to elements.
