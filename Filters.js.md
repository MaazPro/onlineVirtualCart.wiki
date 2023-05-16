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