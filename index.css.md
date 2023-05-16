### Description for codes of SingleProduct.js file
* Line 1:-
  - body tag.
* Line 2:-
  -  Removes the default margin of the body element.
* Line 3 - 5:-
  - specifies a list of font families to be used for the body element. The first font family that is available on the user's device will be used.
* Line 6 - 7:-
  - `webkit-font-smoothing: antialiased;` and `-moz-osx-font-smoothing: grayscale;` are used to improve the rendering of fonts on Webkit (Safari, Chrome) and Firefox.
* Line 10:-
  - code styles.
* Line 11 - 12:-
  - Specifies a list of font families to be used for the code element. The first font family that is available on the user's device will be used. The `monospace` value ensures that the font used is a monospace font.

```css
1 body {
2 margin: 0;
3 font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
4   'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
5   sans-serif;
6 -webkit-font-smoothing: antialiased;
7 -moz-osx-font-smoothing: grayscale;
8 }
9
10 code {
11 font-family: source-code-pro, Menlo, Monaco, Consolas, 'Courier New',
12    monospace;
13 }
```