### Description of code for the Reducer.js file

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