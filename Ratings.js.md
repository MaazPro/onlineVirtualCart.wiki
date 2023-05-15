```javascript
// - Imports AiFillStar and AiOutlineStar from react-icons/ai library
import { AiFillStar, AiOutlineStar } from "react-icons/ai";

// - The rating component takes in 3 props rating, onClick and style.
// - 
const Rating = ({ rating, onClick, style }) => {
  return (
    <>
      {/* - The array represents the 5 stars. */}
      {[...Array(5)].map((_, i) => (
      //  - The onClick function is coming from the parent component which is the current state value.
       <span key={i} onClick={() => onClick(i)} style={style}>
           {/*- If the rating is more than the current index (i) then render the filled star icon else render the unfilled star icon.  */}
          {rating > i ? (
            // -Stars that are filled with color with a size of 15px.
            <AiFillStar fontSize="15px" />
          ) : (
            // -The unfilled stars with a size of 15px.
            <AiOutlineStar fontSize="15px" />
          )}
        </span>
      ))}
    </>
  );
};

export default Rating;

```