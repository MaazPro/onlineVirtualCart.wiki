```javascript
// - Imports the shopping cart icon from react-icons/fa.
import { FaShoppingCart } from "react-icons/fa";
// - - Imports the shopping cart icon from react-icons/ai.
import { AiFillDelete } from "react-icons/ai";
// Imports the components from the react bootstrap 4 library.
import {
  Badge,
  Button,
  Container,
  Dropdown,
  FormControl,
  Nav,
  Navbar,
} from "react-bootstrap";
// - Imports the "Link" component and "useLocation" hook from react-router-dom.
import { Link, useLocation } from "react-router-dom";
// - Imports CartState defined in Context.js file.
import { CartState } from "../context/Context";
// - Imports styles.css file.
import "./styles.css";

/*
- The CartState context hook is being used to access the state and dispatch functions from the cart context.
- The CartState hook returns an object that contains the state and dispatch functions for managing the cart state.
- The object destructuring syntax is used to extract the "cart" property from the state object, as well as the "dispatch" and "productDispatch" functions.
- "cart" represents the current state of the cart.
- "dispatch" is a function used to dispatch actions to update the cart state.
- "productDispatch" is a separate dispatch function used for product-related actions.
*/
const Header = () => {
  const {
    state: { cart },
    dispatch,
    productDispatch,
  } = CartState();

  return (
    // - Navbar components is a container which holds all the nested components that make up the top Navbar section.
    // - It is given 2 attributes. It has a height of 80 and background color of rgba(3, 2, 54).
    <Navbar style={{ height: 80, backgroundColor: "rgba(3, 2, 54)" }}>
      {/* Inside of the Navbar this container provides sufficient spacing on both sides and keeps the nested components aligned in the center */}
      <Container>
        {/* This component holds the "Online Virtual Cart" title on the top left of the Navbar */}
        <Navbar.Brand>
          {/* The link components brings the user back to the homepage when clicked */}
          <Link to="/"> <span style = {{color : "white"}}>Online Virtual Cart</span></Link>
        </Navbar.Brand>
        {useLocation().pathname.split("/")[1] !== "cart" && (
        // - Search component which holds the "Form Control" component.
        <Navbar.Text className="search">
         {/* - For textual form controls—like inputs and textareas  the FormControl component is used. It is a self closing tag. In this project it is used in place of input field.  */}
         {/* - FormControl adds some additional styles for general appearance, focus state, sizing, and more. */}
         {/* - It has a width of 500, border radius of 10px, backgroud color of  rgb(142,140,138) and text color of rgb(213,212,211). 
             - It has a placeholder of with the value of "Search Products Here".
             - It has a class name  "m-auto" which stands for margin-auto which is a bootstrap 4 class name. This creates equal spacing on both sides.*/}
            <FormControl
              style={{ width: 500, borderRadius: "10px", backgroundColor: "rgb(142,140,138)" , color: "rgb(213,212,211)" }}
              type="search"
              placeholder="Search Products Here"
              className="m-auto"
              aria-label="Search"
              onChange={(e) => {
                productDispatch({
                  type: "FILTER_BY_SEARCH",
                  payload: e.target.value,
                });
              }}
            />
          </Navbar.Text>
        )}
        {/* - Nav component which holds all the components that make up the cart drop down option. */}
        <Nav>
         {/* - The basic Dropdown is composed of a wrapping Dropdown and inner <DropdownMenu>, and <DropdownToggle>. 
             - It will aligned on the right. */}
          <Dropdown alignRight>
              {/* - By default the <Dropdown.Toggle> will render a Button component and accepts all the same props.  
                  - It has background color of rgb(6,199,25 and border radius of 10px.*/}
            <Dropdown.Toggle style={{ backgroundColor: "rgb(6,199,25)" , borderRadius: "10px"}}>
             {/* - This is the cart icon which is embedded in the button. It takes 2 attributes which define its color and size. */}
              <FaShoppingCart color="white" fontSize="25px" />
              {/* This pair tags display the amount of items in the cart. */}
              <Badge>{cart.length}</Badge>
            </Dropdown.Toggle>

            <Dropdown.Menu style={{ minWidth: 370 }}>
              {cart.length > 0 ? (
                <>
                  {cart.map((prod) => (
                    <span className="cartitem" key={prod.id}>
                      <img
                        src={prod.image}
                        className="cartItemImg"
                        alt={prod.name}
                      />
                      <div className="cartItemDetail">
                        <span>{prod.name}</span>
                        <span>₹ {prod.price.split(".")[0]}</span>
                      </div>
                      <AiFillDelete
                        fontSize="20px"
                        style={{ cursor: "pointer" }}
                        onClick={() =>
                          dispatch({
                            type: "REMOVE_FROM_CART",
                            payload: prod,
                          })
                        }
                      />
                    </span>
                  ))}
                  <Link to="/cart">
                    <Button style={{ width: "95%", margin: "0 10px", borderRadius: "20px" }}>
                      Go To Cart
                    </Button>
                  </Link>
                </>
              ) : (
                <span style={{ padding: 10 }}>Cart is Empty!</span>
              )}
            </Dropdown.Menu>
          </Dropdown>
        </Nav>
      </Container>
    </Navbar>
  );
};

// - Exports the Header file.
export default Header;
```