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

export default Home;

```