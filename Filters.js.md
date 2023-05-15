```javascript
// - Imports Button and Form from react-bootstrap
import { Button, Form } from "react-bootstrap";
// - Imports CartState  from Context.js
import { CartState } from "../context/Context";
// - Imports Rating  from Rating.js
import Rating from "./Rating";

const Filters = () => {
  const {
    productDispatch,
    productState: { byStock, byFastDelivery, sort, byRating },
  } = CartState();

  // make state for rating

  return (
    // - A root element div with a class name of filters which holds all the component that make up the filter option.
    <div className="filters">
      {/* This assigns the title class to "Filter Products"  text.*/}
      <span className="title">Filter Products</span>
      <span>
        {/* - Radio button */}
        <Form.Check
          inline
          label="Ascending"
          name="group1"
          type="radio"
          id={`inline-1`}
          onChange={() =>
            productDispatch({
              type: "SORT_BY_PRICE",
              payload: "lowToHigh",
            })
          }
          checked={sort === "lowToHigh" ? true : false}
        />
      </span>
      <span>
        {/* - Radio button */}
        <Form.Check
          inline
          label="Descending"
          name="group1"
          type="radio"
          id={`inline-2`}
          onChange={() =>
            productDispatch({
              type: "SORT_BY_PRICE",
              payload: "highToLow",
            })
          }
          checked={sort === "highToLow" ? true : false}
        />
      </span>
      <span>
        {/* - Checkbox */}
        <Form.Check
          inline
          label="Include Out of Stock"
          name="group1"
          type="checkbox"
          id={`inline-3`}
          onChange={() =>
            productDispatch({
              type: "FILTER_BY_STOCK",
            })
          }
          checked={byStock}
        />
      </span>
      <span>
        {/* - Checkbox */}
        <Form.Check
          inline
          label="Fast Delivery Only"
          name="group1"
          type="checkbox"
          id={`inline-4`}
          onChange={() =>
            productDispatch({
              type: "FILTER_BY_DELIVERY",
            })
          }
          checked={byFastDelivery}
        />
      </span>
      <span>
        {/* This creates a label for the rating text with spacing on the right of 10. */}
        <label style={{ paddingRight: 10 }}>Rating: </label>
        {/* - Rating component. 
            - */}
        <Rating
          rating={byRating}
          onClick={(i) =>
            productDispatch({
              type: "FILTER_BY_RATING",
              payload: i + 1,
            })
          }
          style={{ cursor: "pointer" }}
        />
      </span>
      {/* - The button components which clears the selected filter option on the side panel.
          - It has a background color of  rgb(66,69,90) and a border radius of 20px.*/}
      <Button
        style = {{backgroundColor: "rgb(66,69,90)", borderRadius: "20px" }}
        onClick={() =>
          productDispatch({
            type: "CLEAR_FILTERS",
          })
        }
      >
        Clear Filters
      </Button>
    </div>
  );
};

export default Filters;

```