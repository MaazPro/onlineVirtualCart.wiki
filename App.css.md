### Anchor tag
* Targetting the link component which overrides the default style of react bootstrap 4
```css
a {
  text-decoration: none !important;
  color: inherit !important;
}
```
###  Scroll bar
* This targets the scrollbars that appear on the right-hand side of the body element on webkit-based browsers (such as Safari and Chrome).
* This sets the width of the scrollbar to 5 pixels. This means that the scrollbar will be relatively thin compared to the default scrollbar width.
```css
body::-webkit-scrollbar {
  width: 5px;
}
```
### Scroll bar track
* This CSS code is part of customizing the scrollbar for webkit-based browsers (such as Safari and Chrome) by styling the scrollbar track. 
* box-shadow applies a box shadow to the scrollbar track. The inset keyword here creates an inner shadow, which gives the impression that the scrollbar track is slightly sunken into the element it's attached to. The 0 0 6px part defines the size and blur of the shadow. Finally, rgba(0, 0, 0, 0.3) defines the color and transparency of the shadow. In this case, it's a semi-transparent black color.
```css
body::-webkit-scrollbar-track {
box-shadow: inset 0 0 6px rgba(0, 0, 0, 0.3);
}
```
### Scrollbar thumb
* This CSS code is part of customizing the scrollbar for webkit-based browsers (such as Safari and Chrome) by styling the scrollbar thumb.
* Background color is set to dark grey.
* outline sets an outline around the scrollbar thumb. The 1px value sets the width of the outline, while solid defines the style (in this case, a solid line). Finally, slategrey sets the color of the outline. This helps to visually separate the scrollbar thumb from the surrounding content, and can make it easier to see when it's being dragged.
```css
body::-webkit-scrollbar-thumb {
  background-color: darkgrey;
  outline: 1px solid slategrey;
}
```
