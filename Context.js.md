### Code description for the file Context.js
* Line 1:-
  - Imports createContext, useContext, useReducer from rect library.
* Line 2:-
  - Imports faker from faker library.
  - faker is a JavaScript library used to generate fake data for testing and development purposes. In React, faker can be used to generate random data to populate components such as forms, tables, or lists during the development process.
  - It was installed from terminal using the command "npm i faker". 
* Line 3:-
  - Imports the cartReducer and productReducer from Reducers.js file.
* Line 5:-
  - "createContext" is a method provided by the React library that is used to create a new context object. 
  - A context object in React is a way for components to share data without having to pass it down through multiple levels of nested components via props.
* Line 6:-
  - This only renders 1 type of data therefore it will not display random data when data is called repeatedly.
6 faker.seed(99);
* Line 8:-
  - "children" prop is coming from index.js.
* Line 9:-
  - This creates an empty undefined array with a length of 20.
* Line 10:-
  - Assigning Id values to "id" from the database.
* Line 11:-
  - Assigning product name values to "name" from commerce.
* Line 12:-
  - Assigning price  values to "price" from commerce.
* Line 13:-
  - Assigning images  to "image" from random.
* Line 14:-
  - Assigning a random element from the array to "inStock" property.
* Line 15:-
  - Assigning true or false value from the database to "fastDelivery" property.
* Line 16:-
  - Assigning a random element from the array to "ratings" property.
* Line 19:-
  - This project uses useReducer hook instead of useState hook as the latter would make state management more complex.
  - "cartReducer" is used to change the state. It is coming from the "Reducers.js file ." 
* Line 20:-
  - The products value is coming from the array declared previosly with a length of 20.
* Line 21:-
  - The "cart" property if assigned a value of 0 initialy as this value is what is displayed on the cart toggle button that shows the number of items selected.
* Line 24 - 29:-
  - useReducer hook.
  - The first argument passed to "useReducer" is the "productReducer" function. This function is responsible for updating the state based on dispatched actions. It defines the state transitions for different actions.
  - The second argument passed to "useReducer" is the initial state of the "productState" variable.
  - The second argument passed to "useReducer" is the initial state of the "productState" variable.
  - The "useReducer" hook returns an array with two elements: "productState" and "productDispatch".
  - "productState" represents the current state managed by the reducer function.
  - "productDispatch" is a function that allows dispatching actions to update the state.  
  - The initial state for productState includes 4 properties.
1.      byStock (boolean): Indicates whether the products should be filtered by stock availability.
1.      byFastDelivery (boolean): Indicates whether the products should be filtered by fast delivery availability.
1.      byRating (number): Represents the minimum rating required for products to be included in the filter.
1.      searchQuery (string): Represents the search query used to filter products based on a specific search term.
  
    - The "productState" and "productDispatch" variables can be used within the component to access the state values and dispatch actions respectively.
   - It's important to note that the productReducer function, which handles state 

* Line 34 -37:-
  - Sending state and dispatch through the component to the Reducer.js file.
* Line 40 - 42:-
  -  "useContext()" is a hook that allows components to consume data from a context object created by the "createContext()" function. It is a way to pass data down through the component tree without having to explicitly pass it through props. The Cart object was declared on line 14 and is assigned value on line 42 
* Line 44:-
  -  Exports this file in order for the Reducer.js to import it.

```javascript


1 import { createContext, useContext, useReducer } from "react";

2 import faker from "faker";

3 import { cartReducer, productReducer } from "./Reducers";

5 const Cart = createContext();

6 faker.seed(99);


8 const Context = ({ children }) => {
  
9 const products = [...Array(20)].map(() => ({

10   id: faker.datatype.uuid(),
 
11   name: faker.commerce.productName(),
 
12   price: faker.commerce.price(),
 
13   image: faker.random.image(),
 
14   inStock: faker.random.arrayElement([0, 3, 5, 6, 7]),
 
15   fastDelivery: faker.datatype.boolean(),
  
16   ratings: faker.random.arrayElement([1, 2, 3, 4, 5]),
17  }));
  
19  const [state, dispatch] = useReducer(cartReducer, {
    
20   products: products,
  
21   cart: [],
22 });

24 const [productState, productDispatch] = useReducer(productReducer, {
    byStock: false,
    byFastDelivery: false,
    byRating: 0,
    searchQuery: "",
 29 });

 // console.log(productState);

33 return (
   
34    <Cart.Provider value={{ state, dispatch, productState, productDispatch }}>
35      {children}
36    </Cart.Provider>
37  );
38 };

40 export const CartState = () => {
 
41  return useContext(Cart);
42 };

44 export default Context;

```