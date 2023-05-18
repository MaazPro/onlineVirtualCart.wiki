### Description of Code for the file Header.js
* Line 1:-
    - Imports the shopping cart icon from react-icons/fa.
* Line 2:-
   - Imports the shopping cart icon from react-icons/ai.
* Line 3 - 11:-
   - Imports the components from the react bootstrap 4 library.
* Line 12:-
   - Imports the "Link" component and "useLocation" hook from react-router-dom.
* Line 13:-
   - Imports CartState defined in Context.js file.
* Line 14:-
   - Imports styles.css file.
* Line 16 - 21:-
   - The CartState context hook is being used to access the 
     state and dispatch functions from the cart context.
   - The CartState hook returns an object that contains the state and dispatch functions for managing the cart state.
   - The object destructuring syntax is used to extract the "cart" property from the state object, as well as the "dispatch" 
     and "productDispatch" functions.
   - "cart" represents the current state of the cart.
   - "dispatch" is a function used to dispatch actions to update the cart state.
   - "productDispatch" is a separate dispatch function used for product-related actions.
* Line 24:-
   - Navbar components is a container which holds all the nested components that make up the top Navbar section.
   - It is given 2 attributes. It has a height of 80 and background color of rgba(3, 2, 54).
* Line 25:-
   - Inside of the Navbar this container provides sufficient spacing on both sides and keeps the nested components aligned in the center
* Line 26:-
   - This component holds the "Online Virtual Cart" title on the top left of the Navbar.
* Line 27:-
   - This component holds the "Online Virtual Cart" title on the top. 
* Line 30:-
   - Search component which holds the "Form Control" component.
* Line 31 - 43:-
   - For textual form controls—like inputs and textareas  the FormControl component is used. It is a self closing tag. In this project it is used in place of input field.  
   - FormControl adds some additional styles for general appearance, focus state, sizing, and more. */}
   - It has a width of 500, border radius of 10px, backgroud color of  rgb(142,140,138) and text color of rgb(213,212,211). 
   - It has a placeholder of with the value of "Search Products Here".
   - It has a class name  "m-auto" which stands for margin-auto which is a bootstrap 4 class name. This creates equal spacing on both sides.
* Line 46:-
   - Nav component which holds all the components that make up the cart drop down option.
* Line 47:-
   - The basic Dropdown is composed of a wrapping Dropdown and inner <DropdownMenu>, and <DropdownToggle>. 
   - It will aligned on the right.
* Line 48:-
   - By default the <Dropdown.Toggle> will render a Button component and accepts all the same props.  
   - It has background color of rgb(6,199,25 and border radius of 10px.
* Line 49:-
   - This is the cart icon which is embedded in the button. It takes 2 attributes which define its color and size.
* Line 50:-
   - This pair tags display the amount of items in the cart.
* Line 53 - 89:-
   - The "<Dropdown.Menu>" component is part of a dropdown menu component, possibly from a UI library or custom 
                implementation.
   - The "style" prop is used to apply inline CSS styling to the "<Dropdown.Menu>" component, setting its minimum 
                  width to 370 pixels.
   - The conditional rendering is performed based on the length of the "cart" array. If the array is not empty 
                "(cart.length > 0)" , the cart items and a "Go To Cart" button will be rendered. Otherwise, a message 
                 indicating an empty cart will be displayed.  
   - Within the conditional rendering, a loop "(cart.map())" is used to iterate over the items in the "cart" array 
                 and render them individually.
   - Each cart item is wrapped in a "<span>" element with the className "cartitem" and a unique "key" attribute set 
                to the "prod.id".
   - An "<img>" element is used to display the product image, sourced from the "prod.image" property. It has the 
                className "cartItemImg" and an alt attribute set to the "prod.name". 
   - A  "<div>" element with the className "cartItemDetail" contains information about the product, such as its name 
                and price.
   - The product name is displayed within a "<span>" element, while the price (extracted from the "prod.price" 
                property) is displayed with the "₹" symbol. 
   - An "<AiFillDelete>" component (possibly an icon) is rendered with the ability to delete the corresponding 
                product from the cart. The "onClick" event triggers a dispatch action to remove the product from the cart using 
                the "REMOVE_FROM_CART" action type and the "prod" object as the payload.
   - Below the cart items, a "<Link>" component is used to navigate to a "/cart" route when the "Go To Cart" button 
                is clicked. The button itself is a "<Button>" component with custom styling applied through the "style" prop. 
   - If the "cart" array is empty, a message stating "Cart is Empty!" is rendered within a "<span>" element with 
                padding applied.
* Line :-
   -
* Line :-
   -
* Line :-
   -
```javascript
// - Imports the shopping cart icon from react-icons/fa.
1 import { FaShoppingCart } from "react-icons/fa";
// - - Imports the shopping cart icon from react-icons/ai.
2 import { AiFillDelete } from "react-icons/ai";
// Imports the components from the react bootstrap 4 library.
3 import {
4  Badge,
5  Button,
6  Container,
7  Dropdown,
8  FormControl,
9  Nav,
10  Navbar,
11 } from "react-bootstrap";
// - Imports the "Link" component and "useLocation" hook from react-router-dom.
12 import { Link, useLocation } from "react-router-dom";
// - Imports CartState defined in Context.js file.
13 import { CartState } from "../context/Context";
// - Imports styles.css file.
14 import "./styles.css";

/*
- The CartState context hook is being used to access the state and dispatch functions from the cart context.
- The CartState hook returns an object that contains the state and dispatch functions for managing the cart state.
- The object destructuring syntax is used to extract the "cart" property from the state object, as well as the "dispatch" and "productDispatch" functions.
- "cart" represents the current state of the cart.
- "dispatch" is a function used to dispatch actions to update the cart state.
- "productDispatch" is a separate dispatch function used for product-related actions.
*/
16 const Header = () => {
17  const {
18    state: { cart },
19    dispatch,
20    productDispatch,
21  } = CartState();

23  return (
    // - Navbar components is a container which holds all the nested components that make up the top Navbar section.
    // - It is given 2 attributes. It has a height of 80 and background color of rgba(3, 2, 54).
24    <Navbar style={{ height: 80, backgroundColor: "rgba(3, 2, 54)" }}>
      {/* Inside of the Navbar this container provides sufficient spacing on both sides and keeps the nested components aligned in the center */}
25      <Container>
        {/* This component holds the "Online Virtual Cart" title on the top left of the Navbar */}
26        <Navbar.Brand>
          {/* The link components brings the user back to the homepage when clicked */}
27          <Link to="/"> <span style = {{color : "white"}}>Online Virtual Cart</span></Link>
28        </Navbar.Brand>
29        {useLocation().pathname.split("/")[1] !== "cart" && (
        // - Search component which holds the "Form Control" component.
30        <Navbar.Text className="search">
         {/* - For textual form controls—like inputs and textareas  the FormControl component is used. It is a self closing tag. In this project it is used in place of input field.  */}
         {/* - FormControl adds some additional styles for general appearance, focus state, sizing, and more. */}
         {/* - It has a width of 500, border radius of 10px, backgroud color of  rgb(142,140,138) and text color of rgb(213,212,211). 
             - It has a placeholder of with the value of "Search Products Here".
             - It has a class name  "m-auto" which stands for margin-auto which is a bootstrap 4 class name. This creates equal spacing on both sides.*/}
31            <FormControl
32              style={{ width: 500, borderRadius: "10px", backgroundColor: "rgb(142,140,138)" , color: "rgb(213,212,211)" }}
33              type="search"
34              placeholder="Search Products Here"
35              className="m-auto"
36              aria-label="Search"
37              onChange={(e) => {
38                productDispatch({
39                  type: "FILTER_BY_SEARCH",
40                  payload: e.target.value,
41                });
42              }}
43            />
44          </Navbar.Text>
45        )}
        {/* - Nav component which holds all the components that make up the cart drop down option. */}
46        <Nav>
         {/* - The basic Dropdown is composed of a wrapping Dropdown and inner <DropdownMenu>, and <DropdownToggle>. 
             - It will aligned on the right. */}
47          <Dropdown alignRight>
              {/* - By default the <Dropdown.Toggle> will render a Button component and accepts all the same props.  
                  - It has background color of rgb(6,199,25 and border radius of 10px.*/}
48            <Dropdown.Toggle style={{ backgroundColor: "rgb(6,199,25)" , borderRadius: "10px"}}>
             {/* - This is the cart icon which is embedded in the button. It takes 2 attributes which define its color and size. */}
49              <FaShoppingCart color="white" fontSize="25px" />
              {/* This pair tags display the amount of items in the cart. */}
50              <Badge>{cart.length}</Badge>
51            </Dropdown.Toggle>
            {/* 
              - The "<Dropdown.Menu>" component is part of a dropdown menu component, possibly from a UI library or custom 
                implementation.
              - The "style" prop is used to apply inline CSS styling to the "<Dropdown.Menu>" component, setting its minimum 
                  width to 370 pixels.
              - The conditional rendering is performed based on the length of the "cart" array. If the array is not empty 
                "(cart.length > 0)" , the cart items and a "Go To Cart" button will be rendered. Otherwise, a message 
                 indicating an empty cart will be displayed.  
              -  Within the conditional rendering, a loop "(cart.map())" is used to iterate over the items in the "cart" array 
                 and render them individually.
              - Each cart item is wrapped in a "<span>" element with the className "cartitem" and a unique "key" attribute set 
                to the "prod.id".
              - An "<img>" element is used to display the product image, sourced from the "prod.image" property. It has the 
                className "cartItemImg" and an alt attribute set to the "prod.name". 
              - A "<div>" element with the className "cartItemDetail" contains information about the product, such as its name 
                and price.
              - The product name is displayed within a "<span>" element, while the price (extracted from the "prod.price" 
                property) is displayed with the "₹" symbol. 
              - An "<AiFillDelete>" component (possibly an icon) is rendered with the ability to delete the corresponding 
                product from the cart. The "onClick" event triggers a dispatch action to remove the product from the cart using 
                the "REMOVE_FROM_CART" action type and the "prod" object as the payload.
              - Below the cart items, a "<Link>" component is used to navigate to a "/cart" route when the "Go To Cart" button 
                is clicked. The button itself is a "<Button>" component with custom styling applied through the "style" prop. 
              - If the "cart" array is empty, a message stating "Cart is Empty!" is rendered within a "<span>" element with 
                padding applied.
              */}
53            <Dropdown.Menu style={{ minWidth: 370 }}>
54              {cart.length > 0 ? (
55                <>
56                  {cart.map((prod) => (
57                    <span className="cartitem" key={prod.id}>
58                      <img
59                        src={prod.image}
60                        className="cartItemImg"
61                        alt={prod.name}
62                      />
63                      <div className="cartItemDetail">
64                        <span>{prod.name}</span>
65                        <span>₹ {prod.price.split(".")[0]}</span>
66                      </div>
67                      <AiFillDelete
68                        fontSize="20px"
69                        style={{ cursor: "pointer" }}
70                        onClick={() =>
71                          dispatch({
72                            type: "REMOVE_FROM_CART",
73                            payload: prod,
74                          })
75                        }
76                      />
77                    </span>
78                  ))}
79                  <Link to="/cart">
80                    <Button style={{ width: "95%", margin: "0 10px", borderRadius: "20px" }}>
81                      Go To Cart
82                    </Button>
83                  </Link>
84                </>
85              ) : (
86                <span style={{ padding: 10 }}>Cart is Empty!</span>
87              )}
88            </Dropdown.Menu>
89          </Dropdown>
90        </Nav>
91      </Container>
92    </Navbar>
93  );
94 };

// - Exports the Header file.
96 export default Header;
```