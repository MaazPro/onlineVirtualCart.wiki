### Description of codes for the Rating.js file
* Line 1:-
   - Imports AiFillStar and AiOutlineStar from react-icons/ai library.
* Line 3:-
   - Function rating component.
   - It takes in 3 props rating, onClick and style.
* Line 6:-
   - The array represents the 5 stars.
* Line 7:-
   - The onClick function is coming from the parent component which is the current state value.
* Line 8 - 12:-
   - If the rating is more than the current index (i) then render the filled star icon else render the unfilled star icon. 
* Line 9:-
   - Stars that are filled with color with a size of 15px.
* Line 11:-
   - The unfilled stars with a size of 15px.
```javascript
// - Imports AiFillStar and AiOutlineStar from react-icons/ai library
1 import { AiFillStar, AiOutlineStar } from "react-icons/ai";

// - The rating component takes in 3 props rating, onClick and style.
// - 
3 const Rating = ({ rating, onClick, style }) => {
4  return (
5   <>
      {/* - The array represents the 5 stars. */}
6      {[...Array(5)].map((_, i) => (
      //  - The onClick function is coming from the parent component which is the current state value.
7      <span key={i} onClick={() => onClick(i)} style={style}>
           {/*- If the rating is more than the current index (i) then render the filled star icon else render the unfilled star icon.  */}
8          {rating > i ? (
            // -Stars that are filled with color with a size of 15px.
9            <AiFillStar fontSize="15px" />
10          ) : (
            // -The unfilled stars with a size of 15px.
11            <AiOutlineStar fontSize="15px" />
12          )}
13        </span>
14      ))}
15    </>
16  );
17};

19 export default Rating;

```