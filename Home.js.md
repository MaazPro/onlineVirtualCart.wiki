* Line :-
   - Inside the function, a variable named `sortedProducts` is initialized with the value of the `products` array.
   - The function performs a series of transformations and filters on the `sortedProducts` array based on certain conditions.
   - The first condition checks if the `sort` variable exists. If it does, the `sortedProducts` array is sorted based on the value of sort. If sort is equal to "lowToHigh," the array is sorted in ascending order of price (`a.price` - `b.price`), otherwise, it is sorted in descending order (b.price - a.price).
   - The second condition checks if `byStock` is false. If it is, the `sortedProducts` array is filtered to include only the products with `inStock` set to `true`.
   - The third condition checks if `byFastDelivery` is true. If it is, the `sortedProducts` array is filtered to include only the products with `fastDelivery` set to `true`.
   - The fourth condition checks if `byRating` has a truthy value. If it does, the `sortedProducts` array is filtered to include only the products with a ratings value greater than or equal to `byRating`.
   - The fifth condition checks if `searchQuery` has a value. If it does, the `sortedProducts` array is filtered to include only the products whose name (converted to lowercase) includes the `searchQuery` value.
   - Finally, the `transformProducts` function returns the `sortedProducts` array after all the transformations and filters have been applied.


```javascript
// - Imports CartState from the Context.js file
import { CartState } from "../context/Context";
// - Imports Filters from Filter class.
import Filters from "./Filters";
// - Imports SingleProducts component from the file SingleProduct.js
import SingleProduct from "./SingleProduct";

const Home = () => {
  const {
     // - This state contains 2 states cart and products.   
    // - Destructuring it to extract products from the state. This prevents from using the dot operator to access the state values. 
    state: { products },
    // -Product states property values are extracted.
    productState: { sort, byStock, byFastDelivery, byRating, searchQuery },
  } = CartState();

  const transformProducts = () => {
    let sortedProducts = products;

    if (sort) {
      sortedProducts = sortedProducts.sort((a, b) =>
        sort === "lowToHigh" ? a.price - b.price : b.price - a.price
      );
    }

    if (!byStock) {
      sortedProducts = sortedProducts.filter((prod) => prod.inStock);
    }

    if (byFastDelivery) {
      sortedProducts = sortedProducts.filter((prod) => prod.fastDelivery);
    }

    if (byRating) {
      sortedProducts = sortedProducts.filter(
        (prod) => prod.ratings >= byRating
      );
    }

    if (searchQuery) {
      sortedProducts = sortedProducts.filter((prod) =>
        prod.name.toLowerCase().includes(searchQuery)
      );
    }

    return sortedProducts;
  };

  return (
    // - Root class for home page content.
    <div className="home">
      {/* - Filters is the sidebar component. */}
      <Filters />
      {/* - The div below holds all the products. */}
      <div className="productContainer">
        {transformProducts().map((prod) => (
          // - This component takes 2 props a single product and its id.
          <SingleProduct prod={prod} key={prod.id} />
        ))}
      </div>
    </div>
  );
};
// - Exports the `Home` functional component.
export default Home;

```