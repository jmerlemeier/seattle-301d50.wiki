# Grid

## Navigating through the grid
### You can do it this way
* grid-column-start: 1;
* grid-column-end: 3;
* grid-row-start: 6;
* grid-row-end: 2;

### Or this way
* grid-column: span 2
* grid-row: 4/6;

### Or this way, which I like best.
* grid-area: 1 / 1 / 3 / 6;

***

## Changing the order of grid items
* They have a default of 0, but can change using ===>>> order: 4; (can be negative)

***

## Creating the Grid
`#garden {
  display: grid;
grid-template-columns: 50%;
  grid-template-rows: 20% 20% 20% 20% 20%;
}`
* You can use repeat ===>>> grid-template-columns: repeat(8, 12.5%);
* You can also mix units together ===>>> grid-template-columns: 100px, 3em, 40%;
* Fractional is a unit of measurement. ===>>> grid-template-columns: 1fr 5fr; This means one element makes up the left 1/6 of your first row and another the remaining 5/6 (two columns with these widths using fr units).


LENA's LECTURE 8/15/2019
* Holy Grail of websites using floats, flexbox and grid.
* How do we vertically align something nice and easy? line-height: 50px;

## BASE 

body > * {
 border: 1px solid black; //all descendants of body
}

body > header, body > footer {
 background: red;
 line-height: 70px;
 text-align: center;
}

main {
 background: slategray;
}

main > .content {
 background: black;
}

.deck {
 background: pink;
}

.centeredWords {
 display: flex;
 //flex direction can by row or column.
 flex-direction: column; //justify content in the center
 justify-content: center;
 align-items: center;
}

***

## float.css

@media (min-width:960px){
 main {
  overflow: hidden;
 }
 
 main > .content {
  height: 100%;
 }

 nav {
  float: left;
  height: 100%;
  width: 250px;
 }
}

***

## flexbox.css

main {
 display: flex;
 flex-direction: row;
}

nav {
 order: 1;
}

.content {
 order: 2;
}

aside {
 order: 2;
}

***

## grid.css

 main {
 display: grid;
 grid-template-columns: 250px 1 fr 250px;
height: calc(100%-40px);
}

nav {
 order: 1;
}

.content {
 order: 2;
 display: grid;
 grid-template-rows: 50% 50%; //no commas
}

aside {
 order: 3;
}








