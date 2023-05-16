### Code description of the Filters.js file

* Line 1 - 3:-
  - Imports Button and Form from react-bootstrap.
  - Imports CartState  from Context.js.
  - Imports Rating  from Rating.js
* Line 5 - 9:-
  - Functional component.
  - "CartState" hook is used to access the necessary state and dispatch function related to products.
  - productDispatch is the dispatch function used to update the state related to products.
  - productState is an object that contains different state properties related to products, such as byStock, byFastDelivery, sort, and byRating.
* Line 14:-
  -  A root element div with a class name of filters which holds all the component that make up the filter option.
* Line 15:-
  - This assigns the title class to "Filter Products"  text.
* Line 17 - 46:-
  - Form.Check component of bootstrap 4 that is of type "radio" button.
  - This is the radio button that is rendered on the left side nav.
  - The name attribute is set "group1" for both radio. This ensures only 1 radio button gets selected.
  - The first radio button represents the ascending option.
  - The first radio button represents the descending option. 
  - The onChange prop specifies the event handler function to be executed when the radio button's value changes.
  - productDispatch function is called with an action object as an argument. It dispatches an action of type "SORT_BY_PRICE" and payload "lowToHigh" to update the state related to sorting.
  - The checked prop determines whether the radio button is checked or not based on the sort value from the component's state.
  - If sort is equal to "lowToHigh", the radio button will be checked, otherwise, it won't be checked.
  - For the seconf Form.Check component or radio button If sort is equal to "highToLow", the radio button will be checked, otherwise, it won't be checked. 
  - And if sort is equal to "highToLow", the radio button will be checked, otherwise, it won't be checked.
* Line 79:-
  - This creates a label for the rating text with spacing on the right of 10.
* Line 49 - 76:-
   - Checkboxes
   - The Form.Check component is used to create the 2 checkboxes.
   - The inline prop is used to display the checkbox inline with other elements.
   - The label prop specifies the text to be displayed next to the checkbox.
   - The name prop provides a name for the checkbox.
   - The type prop is set to "checkbox" to indicate that this is a checkbox.
   - The id prop assigns a unique identifier to the checkbox.
   - The onChange prop specifies the event handler function to be executed when the checkbox value changes.
   - In the first checkbox the productDispatch function is called with an action object as an argument. It dispatches an action of type "FILTER_BY_STOCK" to update the state related to filtering by stock.
   - In the second checkbox productDispatch function is called with an action object as an argument. It dispatches an action of type "FILTER_BY_DELIVERY" to update the state related to filtering by fast delivery.
   - The checked prop determines whether the checkbox is checked or not based on the byStock value from the component's state.
* Line 79:-
  - This creates a label for the rating text with spacing on the right of 10.
* Line 80 - 89:-
  - Rating component. 
  - The rating prop is passed to the Rating component, which specifies the current rating value based on the             
    byRating value from the component's state.
  - The onClick prop specifies the event handler function to be executed when a rating is clicked.
  - The productDispatch function is called with an action object as an argument. It dispatches an action of type "FILTER_BY_RATING" and payload of i + 1, where i represents the index of the clicked rating. It is assumed that the ratings start from 0, so i + 1 is used to provide a rating value starting from 1. 
  - The style prop is used to apply inline CSS styles to the Rating component.
  - The cursor: "pointer" style is applied to change the cursor appearance to a pointer when hovering over the Rating component, indicating that it is clickable.
* Line 91 - 98:-
   - The button components which clears the selected filter option on the side panel.
   - It has a background color of  rgb(66,69,90) and a border radius of 20px.
   - The onClick prop specifies the event handler function to be executed when the button is clicked.
   - The productDispatch function is called with an action object as an argument. It dispatches an action of type "CLEAR_FILTERS" to update the state and clear the applied filters.
   - The text "Clear Filters" is placed within the Button component, which represents the label or content of the button.
```javascript
// - Imports Button and Form from react-bootstrap
1 import { Button, Form } from "react-bootstrap";
// - Imports CartState  from Context.js
2 import { CartState } from "../context/Context";
// - Imports Rating  from Rating.js
3 import Rating from "./Rating";

5 const Filters = () => {
6  const {
7    productDispatch,
8    productState: { byStock, byFastDelivery, sort, byRating },
9  } = CartState();

  // make state for rating

13  return (
    // - A root element div with a class name of filters which holds all the component that make up the filter option.
14    <div className="filters">
      {/* This assigns the title class to "Filter Products"  text.*/}
15      <span className="title">Filter Products</span>
16      <span>
        {/* - Radio button */}
17        <Form.Check
18          inline
19          label="Ascending"
20          name="group1"
21          type="radio"
22          id={`inline-1`}
23          onChange={() =>
24            productDispatch({
25              type: "SORT_BY_PRICE",
26              payload: "lowToHigh",
27            })
28          }
29          checked={sort === "lowToHigh" ? true : false}
30        />
31      </span>
32      <span>
        {/* - Radio button */}
33        <Form.Check
34          inline
35          label="Descending"
36          name="group1"
37          type="radio"
38          id={`inline-2`}
39          onChange={() =>
40            productDispatch({
41              type: "SORT_BY_PRICE",
42              payload: "highToLow",
43            })
44          }
45          checked={sort === "highToLow" ? true : false}
46        />
47      </span>
48      <span>
        {/* - Checkbox */}
49        <Form.Check
50          inline
51          label="Include Out of Stock"
52          name="group1"
53          type="checkbox"
54          id={`inline-3`}
55          onChange={() =>
56            productDispatch({
57              type: "FILTER_BY_STOCK",
58            })
59          }
60          checked={byStock}
61        />
62      </span>
63      <span>
        {/* - Checkbox */}
64        <Form.Check
65          inline
66         label="Fast Delivery Only"
67          name="group1"
68          type="checkbox"
69          id={`inline-4`}
70          onChange={() =>
71            productDispatch({
72            type: "FILTER_BY_DELIVERY",
73           })
74         }
75         checked={byFastDelivery}
76       />
77     </span>
78    <span>
        {/* This creates a label for the rating text with spacing on the right of 10. */}
79        <label style={{ paddingRight: 10 }}>Rating: </label>
        {/* - Rating component. 
            - */}
80        <Rating
81          rating={byRating}
82          onClick={(i) =>
83            productDispatch({
84              type: "FILTER_BY_RATING",
85              payload: i + 1,
86            })
87          }
88          style={{ cursor: "pointer" }}
89        />
90      </span>
      {/* - The button components which clears the selected filter option on the side panel.
          - It has a background color of  rgb(66,69,90) and a border radius of 20px.*/}
91      <Button
92        style = {{backgroundColor: "rgb(66,69,90)", borderRadius: "20px" }}
93        onClick={() =>
94          productDispatch({
95           type: "CLEAR_FILTERS",
96         })
97       }
98     >
99       Clear Filters
100     </Button>
101   </div>
102 );
103 };

105 export default Filters;

```