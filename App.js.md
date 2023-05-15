### Comments
* line 1 imports App.css file.
* line 2 imports Header.jsfile.
* line 3 imports BrowserRouter and Route components from react-router-dom library.
* line 4 imports Home.js file.
* line 5 imports Cart.js file.
* line 9:-
  - This component was installed through the terminal by using the command "npm i react-router-dom".
  - The entire project is wrapped with this component.
* line 10:- 
  - Injecting the header component here.
* line 12:- 
  - Route component is given 2 props. The first defines its route and the second ensures it does not collide with another component with the same value for route, such as the link component.  
* line 13:- 
  - Injecting the header component here.
* line 15:- 
  - The route component encapsulate the Cart component.
* line 16:- 
  - Injecting the Cart component here.
```javascript
1 import "./App.css";
2 import Header from "./components/Header";
3 import { BrowserRouter, Route } from "react-router-dom";
4 import Home from "./components/Home";
5 import Cart from "./components/Cart";
6 
7 function App() {
8  return (
9    <BrowserRouter>
10      <Header />
11      <div className="App">
12        <Route path="/" exact>
13        <Home />
14       </Route>
15      <Route path="/cart">
16      <Cart />
17      </Route>
18    </div>
19   </BrowserRouter>
20  );
21  }

export default App;

```