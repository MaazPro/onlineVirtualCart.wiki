```javascript
// - Imports Card and Button component from the react-bootstrap library.
import { Card, Button } from "react-bootstrap";
// - Imports CarState component from Context.js file.
import { CartState } from "../context/Context";
// - Imports the Rating component from Rating.js file.
import Rating from "./Rating";

// -This component will contain detail of a single product.
// -The prop "prod" contains a single product. Product data is passed to from Home.js class.
const SingleProduct = ({ prod }) => {
  const {
    state: { cart },
    dispatch,
  } = CartState();

  return (
    <div className="products">
      {/* The root component that holds all the nested components of the product card. */}
      <Card>
        {/* - Product image component that takes three props.
              */}
        <Card.Img variant="top" src={prod.image} alt={prod.name} />
        {/* -Card.Body encapsulate all the details regarding the product except for the image.
            - This subsection is displayed below the image. */}
        <Card.Body>
          {/* -This component renders the name of the product */}
          <Card.Title>{prod.name}</Card.Title>
         {/* - This component encapsulates product price, delivery time and star ratings*/}
          <Card.Subtitle style={{ paddingBottom: 10 }}>
           {/* - This span displays the product price */}
            <span>₹ {prod.price.split(".")[0]}</span>
            {/* - The if statement checks if the fast delivery option is true. 
            If so it renders the "Fast Delivery text else it displays " days delivery" text. */}
            {prod.fastDelivery ? (
              <div>Fast Delivery</div>
            ) : (
              <div>4 days delivery</div>
            )}
            {/* - This component renders the ratings icons */}
            <Rating rating={prod.ratings} />
          </Card.Subtitle>
          {cart.some((p) => p.id === prod.id) ? (
            // - This components is rendered after the product has been added to the cart.
          //   - It takes 1 prop. Variant prop turns the color to red.
          //   - style attribute adds a border radius of 20px which rounds its corners.
            <Button
              variant="danger"
              style={{borderRadius: "20px"}}
              onClick={() =>
                dispatch({
                  type: "REMOVE_FROM_CART",
                  payload: prod,
                })
              }
            >
              Remove from Cart
            </Button>
          ) : (
            // - This component is rendered when the product is not in the cart.
            // - It's default appearance is blue therefore it has no variant.
            // - It's style attribute adds adds a background color of rgb(0,26,255).  
            <Button style = {{backgroundColor: "rgb(0,26,255)", borderRadius: "20px"}}
              onClick={() =>
                dispatch({
                  type: "ADD_TO_CART",
                  payload: prod,
                })
              }
              // This property enabled when the product is not in stock.
              // The value is coming for the following codes "inStock: faker.random.arrayElement([0, 3, 5, 6, 7])" from the Context.js file. The number in the array is selected at random. 
              disabled={!prod.inStock}
            >
              {/* - If statement that checks if the prodict is in stock. It displays "Out of Stock" when the condition is true and "Add to Cart" when the condition is false. */}
              {!prod.inStock ? "Out of Stock" : "Add to Cart"}
            </Button>
          )}
        </Card.Body>
      </Card>
    </div>
  );
};

export default SingleProduct;

```