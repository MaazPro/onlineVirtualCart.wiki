```javascript
import "./App.css";
import Header from "./components/Header";
import { BrowserRouter, Route } from "react-router-dom";
import Home from "./components/Home";
import Cart from "./components/Cart";

function App() {
  return (
    // -This component was installed through the terminal by using the command "npm i react-router-dom".
    // -The entire project is wrapped with this component.
    <BrowserRouter>
    {/* Injecting the header component here. */}
      <Header />
      <div className="App">
        {/* - Route component is given 2 props. The first defines its route and the second ensures it does not collide with another component with the same value for route, such as the link component. */}
        <Route path="/" exact>
        {/* Injecting the header component here.  */}
          <Home />
        </Route>
        {/* The route component encapsulate the Cart component. */}
        <Route path="/cart">
        {/* Injecting the header component here.  */}
          <Cart />
        </Route>
      </div>
    </BrowserRouter>
  );
}

export default App;

```