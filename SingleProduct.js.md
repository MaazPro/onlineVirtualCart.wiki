### Description for codes of SingleProduct.js file
* Line 1:-
   - Imports Card and Button component from the react-bootstrap library.
* Line 2:-
   - Imports CarState component from Context.js file.
* Line 3:-
   - Imports the Rating component from Rating.js file.
* Line 5 - 7:-
   - This component will contain detail of a single product.
   - The prop "prod" contains a single product. Product data is passed to from Home.js class. 
* Line 12:-
   - The root component that holds all the nested components of the product card.
* Line 14:-
   - Card.Body encapsulate all the details regarding the product except for the image.
   - This subsection is displayed below the image.
* Line 16:-
   - This component renders the name of the product.
* Line 17:-
   - This component encapsulates product price, delivery time and star ratings.
* Line 18:-
   -  This span displays the product price
* Line 19 - 23:-
   - The if statement checks if the fast delivery option is true. 
            If so it renders the "Fast Delivery text else it displays " days delivery" text. 
* Line 24:-
   - This component renders the ratings icons.
* Line 27 - 39:-
   - This components is rendered after the product has been added to the cart.
   - It takes 1 prop. Variant prop turns the color to red.
   -  style attribute adds a border radius of 20px which rounds its corners.

* Line 40 - 45:-
   - This component is rendered when the product is not in the cart.
   - It's default appearance is blue therefore it has no variant.
   - It's style attribute adds adds a background color of rgb(0,26,255).  
* Line 47:-
   - This property enabled when the product is not in stock. The value is coming from the following codes `inStock: faker.random.arrayElement([0, 3, 5, 6, 7])` from the Context.js file. The number in the array is selected at random. 
* Line 49:-
   - If statement that checks if the prodict is in stock. It displays "Out of Stock" when the condition is true and "Add to Cart" when the condition is false.
```javascript

1 import { Card, Button } from "react-bootstrap";

2 import { CartState } from "../context/Context";

3 import Rating from "./Rating";

// -This component will contain detail of a single product.
// -The prop "prod" contains a single product. Product data is passed to from Home.js class.
5 const SingleProduct = ({ prod }) => {
6 const {
7   state: { cart },
8   dispatch,
9 } = CartState();

11  return (
12    <div className="products">
      {/* The root component that holds all the nested components of the product card. */}
13      <Card>
        {/* - Product image component that takes three props.
              */}
14       <Card.Img variant="top" src={prod.image} alt={prod.name} />
        {/* -Card.Body encapsulate all the details regarding the product except for the image.
            - This subsection is displayed below the image. */}
15       <Card.Body>
          {/* -This component renders the name of the product */}
16        <Card.Title>{prod.name}</Card.Title>
         {/* - This component encapsulates product price, delivery time and star ratings*/}
17         <Card.Subtitle style={{ paddingBottom: 10 }}>
           {/* - This span displays the product price */}
18           <span>₹ {prod.price.split(".")[0]}</span>
            {/* - The if statement checks if the fast delivery option is true. 
            If so it renders the "Fast Delivery text else it displays " days delivery" text. */}
19           {prod.fastDelivery ? (
20            <div>Fast Delivery</div>
21          ) : (
22            <div>4 days delivery</div>
23           )}
            {/* - This component renders the ratings icons */}
24          <Rating rating={prod.ratings} />
25         </Card.Subtitle>
26         {cart.some((p) => p.id === prod.id) ? (
            // - This components is rendered after the product has been added to the cart.
          //   - It takes 1 prop. Variant prop turns the color to red.
          //   - style attribute adds a border radius of 20px which rounds its corners.
27           <Button
28             variant="danger"
29             style={{borderRadius: "20px"}}
30             onClick={() =>
31               dispatch({
32                 type: "REMOVE_FROM_CART",
33                 payload: prod,
34               })
35             }
36           >
37             Remove from Cart
38          </Button>
39         ) : (
            // - This component is rendered when the product is not in the cart.
            // - It's default appearance is blue therefore it has no variant.
            // - It's style attribute adds adds a background color of rgb(0,26,255).  
40           <Button style = {{backgroundColor: "rgb(0,26,255)", borderRadius: "20px"}}
41             onClick={() =>
42               dispatch({
43                 type: "ADD_TO_CART",
44                 payload: prod,
45               })
46             }
              // This property enabled when the product is not in stock.
              // The value is coming for the following codes "inStock: faker.random.arrayElement([0, 3, 5, 6, 7])" from the Context.js file. The number in the array is selected at random. 
47             disabled={!prod.inStock}
48           >
              {/* - If statement that checks if the prodict is in stock. It displays "Out of Stock" when the condition is true and "Add to Cart" when the condition is false. */}
49             {!prod.inStock ? "Out of Stock" : "Add to Cart"}
50           </Button>
51         )}
52       </Card.Body>
53     </Card>
54    </div>
55 );
56};

58 export default SingleProduct;

```