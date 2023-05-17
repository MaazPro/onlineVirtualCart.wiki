```javascript
//  - Imports createContext, useContext, useReducer from rect library.

import { createContext, useContext, useReducer } from "react";
/*  - Imports faker from faker library.
    - faker is a JavaScript library used to generate fake data for testing and development purposes. 
    In React, faker can be used to generate random data to populate components such as forms, tables, or lists during the development process.
    - It was installed from terminal using the command "npm i faker". */
import faker from "faker";
// -Imports the cartReducer and productReducer from Reducers.js file.
import { cartReducer, productReducer } from "./Reducers";

// - createContext is a method provided by the React library that is used to create a new context object. 
// A context object in React is a way for components to share data without having to pass it down through multiple levels of nested components via props.
const Cart = createContext();
// - This only renders 1 type of data therefore it will not display random data when data is called repeatedly.
faker.seed(99);

// - Children prop is coming from index.js .
const Context = ({ children }) => {
  // - This creates an empty undefined array with a length of 20. 
  const products = [...Array(20)].map(() => ({
  //  - Assigning Id values to "id" from the database.
    id: faker.datatype.uuid(),
  //  - Assigning product name values to "name" from commerce.
    name: faker.commerce.productName(),
  //  - Assigning price  values to "price" from commerce.
    price: faker.commerce.price(),
  //  -  Assigning images  to "image" from random.
    image: faker.random.image(),
  //  - Assigning a random element from the array to "inStock" property.
    inStock: faker.random.arrayElement([0, 3, 5, 6, 7]),
  //  - Assigning true or false value from the database to "fastDelivery" property
    fastDelivery: faker.datatype.boolean(),
  //  - Assigning a random element from the array to "ratings" property.
    ratings: faker.random.arrayElement([1, 2, 3, 4, 5]),
  }));
  // - This project uses useReducer hook instead of useState hook as the latter would make state management more complex.
  // - cartReducer is used to change the state. It is coming from the "Reducers.js file ."
  const [state, dispatch] = useReducer(cartReducer, {
    // - The products value is coming from the array declared previosly with a length of 20.
    products: products,
  //  - cart property if assigned a value of 0 initialy as this value is what is displayed on the cart toggle button that shows the number of items selected.
    cart: [],
  });

  const [productState, productDispatch] = useReducer(productReducer, {
    byStock: false,
    byFastDelivery: false,
    byRating: 0,
    searchQuery: "",
  });

 // console.log(productState);

  return (
    // Sending state and dispatch through the component to the Reducer.js file.
    <Cart.Provider value={{ state, dispatch, productState, productDispatch }}>
      {children}
    </Cart.Provider>
  );
};

export const CartState = () => {
  /*
    - useContext() is a hook that allows components to consume data from a context object created by the createContext() function. 
     It is a way to pass data down through the component tree without having to explicitly pass it through props.
  */
 /* - The Cart object was declared on line 14 and is assigned value on line 42.
  */
  return useContext(Cart);
};
// Exports this file in order for the Reducer.js to import it.
export default Context;


```