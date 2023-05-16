### Header class
* This targets an HTML element with a class of "header".
* Line 4:-
   - This sets the display property of the element to "block". This means that the header will take up the full width of its container and start on a new line. 
* Line 5:-
    - This sets the text alignment of the header to "center". This will center any text inside the header element horizontally within the element.
* Line 6:-
   - This sets the font size of the header to 30 pixels. This will make the text inside the header larger and more prominent.
* Line 7:-
   - This sets a margin of 10 pixels above and below the header element. This will create some space around the header, making it more visually distinct from the surrounding content.
```css

3 .header {
4  display: block;
5  text-align: center;
6  font-size: 30px;
7  margin: 10px 0;
8 }
```
### caritem class
* Line 10:-
   - ".cartitem" is a CSS class selector that targets elements with a class of "cartitem".
* Line 11 :-
    - "display:" flex; applies a CSS flexbox layout to the element, allowing the child elements to be easily positioned and aligned.
* Line 12 :-
   - "justify-content: space-between;" positions the child elements with equal space between them, pushing the first and last elements to the edges of the parent element.
* Line 13 :-
   - "align-items: center;" aligns the child elements vertically at the center of the parent element.
* Line 14 :-
   - "margin: 0 20px;" sets the margin on the top and bottom of the element to 0 and the margin on the left and right to 20 pixels.
* Line 15 :-
   - "margin-bottom: 20px;" sets the margin at the bottom of the element to 20 pixels.
```css
10 .cartitem {
11  display: flex;
12  justify-content: space-between;
13  align-items: center;
14  margin: 0 20px;
15  margin-bottom: 20px;
16 }
```
### .carItemImg
* Line 18:-
   - ".cartItemImg" is a CSS class selector that targets elements with a class of "cartItemImg".
* Line 19:-
   - "border-radius: 50%;" sets the border radius of the element to 50%, which will make it circular in shape.
* Line 20:-
   - "width: 50px;" sets the width of the element to 50 pixels.
* Line 21:-
   - "height: 50px;" sets the height of the element to 50 pixels.
* Line 22:-
   - "object-fit: cover;" specifies how the image should be resized to fit within the specified dimensions. In this case, it will cover the entire area of the element, while maintaining its aspect ratio.
```css
18 .cartItemImg {
19  border-radius: 50%;
20  width: 50px;
21  height: 50px;
22  object-fit: cover;
23 }
```
### .carItemDetail
* Line 25:-
   - ".cartItemDetail" This is a class selector used to target an element with the class name "cartItemDetail".
* Line 26:-
   - "display: flex;" This CSS property is used to create a flex container. It enables a flex context for all its direct children.
* Line 27:-
   - "flex: 1;" This is a shorthand property for setting the flex-grow, flex-shrink, and flex-basis properties. In this case, it sets the flex grow value to 1, which means the element will grow to take up available space.
* Line 28:-
   - "padding: 0 20px;" This sets the padding of the element to 0 on the top and bottom, and 20 pixels on the left and right.
* Line 29:-
   - "flex-direction: column;" This property sets the direction of the flex container to be in a column, which means the child elements will be stacked vertically.
```css
25 .cartItemDetail {
26  display: flex;
27  flex: 1;
28  padding: 0 20px;
29  flex-direction: column;
30 }
```
### .home class
* Line 34:-
   - It targets the home class.
* Line 35:-
   - The "display" property is set to "flex", which enables flexbox layout for the element and its children. Thus, any child elements of the "home" class will be laid out as flexible boxes, allowing them to be easily positioned and resized.
```css
/* Home Page */
34 .home {
35  display: flex;
36 }
```
### .filter class
* Line 38:-
   - The CSS selector targets a div element with a class name of filters.
* Line 39:-
   - Sets the background color of the element to a dark blue color. The rgba function is used here to define the color with red, green, blue, and alpha (transparency) values. In this case, the RGB values are 3, 2, and 54, which represent a very dark blue color.
* Line 40:-
   - This sets the text color of the element to white, which will create a high contrast between the text and the dark blue background.
* Line 41:-
   - This sets the padding on all sides of the element to 20 pixels. Padding creates space between the content of the element and its border.
* Line 42:-
   - This sets the element to use a flexbox layout. Flexbox is a CSS layout model that makes it easy to align and distribute elements along a single row or column.
* Line 43:-
   - This sets the direction of the flex container to be column. This means that its child elements will be laid out vertically from top to bottom, instead of horizontally from left to right.
* Line 44-
   - This sets the width of the element to be 20% of the width of its parent element. This means that the element will take up a relatively small amount of space on the page.
* Line 45:-
   - This sets the height of the element to be 86% of the viewport height. vh is a CSS unit that represents the height of the browser viewport, so this means that the element will be a fixed height relative to the height of the user's browser window.
```css

38 .filters {

39  background-color: rgba(3, 2, 54);
 
40  color: white;

41  padding: 20px;
  
42  display: flex;
  
43  flex-direction: column;
  
44  width: 20%;
  
45  height: 86vh;
46 }
```
### span
* Line 48 and 49:-
   - This class targets all the span components within the filter div to create padding at the bottom.
```css
48 .filters > span {
49  padding-bottom: 20px;
50 }
```
### .title class
* Line 52 and 53:-
   - This sets the size of the title of the page on the top left.
```css
52 .title {
53  font-size: 30px;
54 }
```
### .productContainer class
* Line 56:-
   - The CSS selector that targets React Bootstrap 4 component with a class of productContainer.
* Line 57:-
   - This sets the container's display property to flex. This means that the container's child elements will be positioned in a row by default.
* Line 58:-
   - This sets the container's width to 78% of its parent element's width.
* Line 59:-
   - This sets the padding around the container to 20px, creating some space between the container and other elements on the page.
* Line 60:-
   - This sets the flex-wrap property to wrap, which means that child elements will wrap to the next row if there isn't enough space for them to fit on a single row.
* Line 61:-
   - This sets the justify-content property to space-around, which distributes the child elements evenly along the main axis (in this case, the horizontal axis) with space between them.

```css
56 .productContainer {

57  display: flex;

58  width: 78%;
  
59  padding: 20px;

60  flex-wrap: wrap;

61  justify-content: space-around;
62 }
```
### .products class
* Line 64:-
   - The CSS selector targets a div element with a class name of products.
* Line 65:-
   - Provides a horizontal width of 30% of the browser's width.
* Line 66:-
   - This places 10px of spaxing around the div.
```css
64 .products {
65  width: 30%;
66  margin: 10px;
67 }
```
### summary class
* Line 69:-
   - ".summary" is a CSS class selector that targets elements with a class of "summary".
* Line 70:-
   - "width: 30%;" sets the width of the element to 30% of its parent element's width.
```css
69 .summary {
70  width: 30%;
71 }
```
### Media Queries
* Line 74:-
   - The @media rule is used to define a set of CSS styles to be applied when the specified media query is true, in this case, when the maximum width of the screen is 771 pixels.
* Line 75-78:-
   - The .filters class is given a width of 40%, padding of 10px, and margin of 5px. This means that the filters section will take up less space on the screen and be more compact.
* Line 81-82:-
   - The font size of the span element inside the .filters class is decreased to 10px. This is to make the text fit better in the smaller space.
* Line 85-87:-
   - The font size of the .title class is increased to 18px and the !important keyword is added to override any other styles that may be applied to it. This is to make the title more prominent and easier to read on a smaller screen.
* Line 89-92:-
   - The .productContainer class is given a width of 58% and padding of 0. This means that the product container will take up a larger percentage of the screen and the products will be more spread out.
* Line 94-96:-
  - The .search class is given a display property of none and the !important keyword is added. This means that the search bar will be hidden on screens smaller than or equal to 771 pixels.
* Line 98-100:-
   - The .products class is given a width of 100%. This means that the products will take up the full width of the screen on smaller screens.
```css
/* Media Queries */ 
74 @media (max-width: 771px) {
75  .filters {
76    width: 40%;
77    padding: 10px;
78    margin: 5px;
78  }
 
81  .filters > span {
82    font-size: 10px;
83  }
85  .title {
86    font-size: 18px !important;
87  }

89  .productContainer {
90    width: 58%;
91    padding: 0;
92  }

94  .search {
95    display: none !important;
96  }

98  .products {
99    width: 100%;
100  }
101 }

```