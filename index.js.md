```javascript
1 import React from "react";
2 import ReactDOM from "react-dom";
3 import "./index.css";
4 import App from "./App";
5 import Context from "./context/Context";
6 import "bootstrap/dist/css/bootstrap.min.css";
7
8 ReactDOM.render(
9 <React.StrictMode>
10   <Context>
11    <App />
12  </Context>
13 </React.StrictMode>,
14 document.getElementById("root")
15 );
```