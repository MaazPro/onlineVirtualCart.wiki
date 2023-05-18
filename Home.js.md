* Line 1:-
   - Imports CartState from the Context.js file
* Line 2:-
   - Imports Filters from Filter class.
* Line 3:-
   - Imports SingleProducts component from the file SingleProduct.js
* Line 5:-
   - Home functional component.
* Line 7:-
   - This state contains 2 states cart and products.   
    - Destructuring it to extract products from the state. This prevents from using the dot operator to access the state values. 
* Line 8:-
   - Product states property values are extracted.
* Line 11 - 41:-
   - Inside the function, a variable named `sortedProducts` is initialized with the value of the `products` array.
   - The function performs a series of transformations and filters on the `sortedProducts` array based on certain conditions.
   - The first condition checks if the `sort` variable exists. If it does, the `sortedProducts` array is sorted based on the value of sort. If sort is equal to "lowToHigh," the array is sorted in ascending order of price (`a.price` - `b.price`), otherwise, it is sorted in descending order (b.price - a.price).
   - The second condition checks if `byStock` is false. If it is, the `sortedProducts` array is filtered to include only the products with `inStock` set to `true`.
   - The third condition checks if `byFastDelivery` is true. If it is, the `sortedProducts` array is filtered to include only the products with `fastDelivery` set to `true`.
   - The fourth condition checks if `byRating` has a truthy value. If it does, the `sortedProducts` array is filtered to include only the products with a ratings value greater than or equal to `byRating`.
   - The fifth condition checks if `searchQuery` has a value. If it does, the `sortedProducts` array is filtered to include only the products whose name (converted to lowercase) includes the `searchQuery` value.
   - Finally, the `transformProducts` function returns the `sortedProducts` array after all the transformations and filters have been applied.
* Line 44:-
   - Root class for home page content.
* Line 45:-
   - Filters is the sidebar component.
* Line 46:-
   - The div below holds all the products.
* Line 48:-
   - This component takes 2 props a single product and its id.
```javascript
// - Imports CartState from the Context.js file
1 import { CartState } from "../context/Context";
// - Imports Filters from Filter class.
2 import Filters from "./Filters";
// - Imports SingleProducts component from the file SingleProduct.js
3 import SingleProduct from "./SingleProduct";

5 const Home = () => {
6  const {
     // - This state contains 2 states cart and products.   
    // - Destructuring it to extract products from the state. This prevents from using the dot operator to access the state values. 
7    state: { products },
    // -Product states property values are extracted.
8    productState: { sort, byStock, byFastDelivery, byRating, searchQuery },
9  } = CartState();

11  const transformProducts = () => {
12    let sortedProducts = products;

14    if (sort) {
15      sortedProducts = sortedProducts.sort((a, b) =>
16        sort === "lowToHigh" ? a.price - b.price : b.price - a.price
17      );
18    }

20    if (!byStock) {
21      sortedProducts = sortedProducts.filter((prod) => prod.inStock);
22    }

24    if (byFastDelivery) {
25      sortedProducts = sortedProducts.filter((prod) => prod.fastDelivery);
26    }

28    if (byRating) {
29      sortedProducts = sortedProducts.filter(
30       (prod) => prod.ratings >= byRating
31     );
32   }

34    if (searchQuery) {
35      sortedProducts = sortedProducts.filter((prod) =>
36        prod.name.toLowerCase().includes(searchQuery)
37      );
38    }

40    return sortedProducts;
41  };

43  return (
    // - Root class for home page content.
44    <div className="home">
      {/* - Filters is the sidebar component. */}
45      <Filters />
      {/* - The div below holds all the products. */}
46      <div className="productContainer">
        {transformProducts().map((prod) => (
          // - This component takes 2 props a single product and its id.
48          <SingleProduct prod={prod} key={prod.id} />
49        ))}
50      </div>
51    </div>
52  );
53 };
// - Exports the `Home` functional component.
55 export default Home;

```