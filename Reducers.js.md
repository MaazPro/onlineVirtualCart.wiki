### Description of code for the Reducer.js file

* Line 1 -20:-
   - The cartReducer function takes two parameters: "state" and "action".
   - "state" represents the current state of the application or component. 
   - "action" represents an object that contains information about the type of action to be performed and any additional data or payload associated with it.   
   - Inside the cartReducer function, a switch statement is used to determine the action type and perform the corresponding state update.
    - When the action.type is "ADD_TO_CART", a new item is added to the cart. The existing state is spread using the spread operator (...state), and a new cart array is created with the added item and a quantity of 1. The new state is returned.
     - When the "action.type" is "REMOVE_FROM_CART", an item is removed from the cart. The existing state is spread, and the cart array is filtered to exclude the item with a matching "id" from the "action.payload". The new state is returned.
      - If none of the above cases match, the default case is triggered, and the current state is returned unchanged. 
      - The "cartReducer" function is then exported and can be used in conjunction with the "useReducer" hook or any other state management approach in a React application. 
* Line 22 - 39:-
   - The code exports a function called productReducer using the export keyword, making it accessible outside of the current module.
   - The 'productReducer' function takes two parameters: 'state' and 'action'. 
   - 'state' represents the current state of the application or component.  
   - 'action' represents an object that contains information about the type of action to be performed and any additional data or payload associated with it.
   - Inside the "productReducer" function, a "switch" statement is used to determine the action type and perform the corresponding state update. 
   - When the "action.type" is "SORT_BY_PRICE", the "sort" property of the state is updated with the value from "action.payload".  
   - When the "action.type" is "FILTER_BY_STOCK", the byStock property of the state is toggled (reversed) using the ! operator.
   - When the "action.type" is "FILTER_BY_DELIVERY", the byFastDelivery property of the state is toggled (reversed) using the "!" operator.
   - When the "action.type" is "FILTER_BY_RATING", the "byRating" property of the state is updated with the value from "action.payload".    
  - When the "action.type" is "FILTER_BY_SEARCH", the searchQuery property of the state is updated with the value from "action.payload". 
  - When the "action.type" is "CLEAR_FILTERS", the state properties related to filters ("byStock", "byFastDelivery", and "byRating") are reset to their initial values.
  - If none of the above cases match, the default case is triggered, and the current state is returned unchanged.
  - The "productReducer" function is then exported and can be used in conjunction with the useReducer hook or any other state management approach in a React application.    
```javascript
// - This 
// - State is the current value assigned to the component. 
// - The action is the condition, function or option passed to it by the user from an event. 
1 export const cartReducer = (state, action) => {
2  switch (action.type) {
3    case "ADD_TO_CART":
4      return { ...state, cart: [...state.cart, { ...action.payload, qty: 1 }] };
5    case "REMOVE_FROM_CART":
6      return {
7        ...state,
8        cart: state.cart.filter((c) => c.id !== action.payload.id),
9      };
10    case "CHANGE_CART_QTY":
11      return {
12        ...state,
13        cart: state.cart.filter((c) =>
14          c.id === action.payload.id ? (c.qty = action.payload.qty) : c.qty
15        ),
16      };
17    default:
18      return state;
19  }
20 };

22 export const productReducer = (state, action) => {
23  switch (action.type) {
24    case "SORT_BY_PRICE":
25      return { ...state, sort: action.payload };
26    case "FILTER_BY_STOCK":
27      return { ...state, byStock: !state.byStock };
28    case "FILTER_BY_DELIVERY":
29      return { ...state, byFastDelivery: !state.byFastDelivery };
30    case "FILTER_BY_RATING":
31      return { ...state, byRating: action.payload };
32    case "FILTER_BY_SEARCH":
33      return { ...state, searchQuery: action.payload };
34    case "CLEAR_FILTERS":
35      return { byStock: false, byFastDelivery: false, byRating: 0 };
36    default:
37      return state;
38  }
39 };

```