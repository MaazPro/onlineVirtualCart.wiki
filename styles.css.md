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
/* header styles */

3 .header {
4  display: block;
5  text-align: center;
6  font-size: 30px;
7  margin: 10px 0;
8 }
```
```css
.cartitem {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 0 20px;
  margin-bottom: 20px;
}
```

```css
.cartItemImg {
  border-radius: 50%;
  width: 50px;
  height: 50px;
  object-fit: cover;
}
```
```css
.cartItemDetail {
  display: flex;
  flex: 1;
  padding: 0 20px;
  flex-direction: column;
}
```
```css
/* Home Page */

.home {
  display: flex;
}
```

```css
/* - The CSS selector targets a div element with a class name of filters.
 */
.filters {
  /* - Sets the background color of the element to a dark blue color. The rgba function is used here to define the color with red, green, blue, and alpha (transparency) values. In this case, the RGB values are 3, 2, and 54, which represent a very dark blue color.
  */
  background-color: rgba(3, 2, 54);
  /* - This sets the text color of the element to white, which will create a high contrast between the text and the dark blue background. */
  color: white;
  /* - This sets the padding on all sides of the element to 20 pixels. Padding creates space between the content of the element and its border. */
  padding: 20px;
  /* - This sets the element to use a flexbox layout. Flexbox is a CSS layout model that makes it easy to align and distribute elements along a single row or column. */
  display: flex;
  /* - This sets the direction of the flex container to be column. This means that its child elements will be laid out vertically from top to bottom, instead of horizontally from left to right. */
  flex-direction: column;
  /* - This sets the width of the element to be 20% of the width of its parent element. This means that the element will take up a relatively small amount of space on the page. */
  width: 20%;
  /* - This sets the height of the element to be 86% of the viewport height. vh is a CSS unit that represents the height of the browser viewport, so this means that the element will be a fixed height relative to the height of the user's browser window. */
  height: 86vh;
}
```
```css
/* - This class targets all the span components within the filter div to create padding at the bottom. */
.filters > span {
  padding-bottom: 20px;
}
```

```css
/* - This sets the size of the title of the page on the top left.*/
.title {
  font-size: 30px;
}
```
```css
/* The CSS selector that targets React Bootstrap 4 component with a class of productContainer. */
.productContainer {
 /* - This sets the container's display property to flex. This means that the container's child elements will be positioned in a row by default */
  display: flex;
  /* - This sets the container's width to 78% of its parent element's width */
  width: 78%;
  /* - This sets the padding around the container to 20px, creating some space between the container and other elements on the page. */
  padding: 20px;
 /* This sets the flex-wrap property to wrap, which means that child elements will wrap to the next row if there isn't enough space for them to fit on a single row. */
  flex-wrap: wrap;
  /* This sets the justify-content property to space-around, which distributes the child elements evenly along the main axis (in this case, the horizontal axis) with space between them. */
  justify-content: space-around;
}
```
```css
/* The CSS selector targets a div element with a class name of products.*/
.products {
  /* Provides a horizontal width of 30% of the browser's width. */
  width: 30%;
  /* This places 10px of spaxing around the div. */
  margin: 10px;
}
```

```css
.summary {
  width: 30%;
}
```

```css
/* Media Queries */ 
@media (max-width: 771px) {
  .filters {
    width: 40%;
    padding: 10px;
    margin: 5px;
  }
```

```css
  .filters > span {
    font-size: 10px;
  }
```

```css
  .title {
    font-size: 18px !important;
  }
```

```css
  .productContainer {
    width: 58%;
    padding: 0;
  }
```

```css
  .search {
    display: none !important;
  }
```

```css
  .products {
    width: 100%;
  }
}

```