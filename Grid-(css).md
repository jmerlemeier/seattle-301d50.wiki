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