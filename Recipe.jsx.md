* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
```javascript
1 import React from "react";
2 import style from "./recipe.module.css";
3
4 const Recipe = ({title, calories, image,ingredients})=>{
5    return(
6        <div className={style.recipe} >
7        <ol>
8            {ingredients.map((ingredient)=>(
9                <li>{ingredient.text}</li>
10            ))}
11        </ol>
12        <h1>{title}</h1>
13        <p style={{color: "blue", fontWeight: "bold"}}>{Math.ceil(calories)} Calories</p>
14        <img className={style.image} src={image} alt="" />
15        </div>
16    );
17 }
18 export default Recipe;
```