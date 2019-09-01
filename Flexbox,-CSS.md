
### Thanks to:   [:frog:](https://flexboxfroggy.com/)   & [CSS-tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

***

### justify-content:
* flex-start: Items align to the left side of the container.
* flex-end: Items align to the right side of the container.
* center: Items align at the center of the container.
* space-between: Items display with equal spacing between them.
* space-around: Items display with equal spacing around them.

```
/* aligns items horizontally */

#pond {
  display: flex;
  justify-content: flex-end  <-- content in top-right corner
}
```

### align-items:
* flex-start: Items align to the top of the container.
* flex-end: Items align to the bottom of the container.
* center: Items align at the vertical center of the container.
* baseline: Items display at the baseline of the container.
* stretch: Items are stretched to fit the container.

```
/* aligns items vertically */

#pond {
  display: flex;
justify-content: space-around;
align-items: flex-end;
}
```

***

### flex-direction:
* row: Items are placed the same as the text direction.
* row-reverse: Items are placed opposite to the text direction.
* column: Items are placed top to bottom.
* column-reverse: Items are placed bottom to top.

```
#pond {
  display: flex;
 flex-direction: column;
 justify-content: flex-end;
}
```

### order:
Sometimes reversing the row or column order of a container is not enough. In these cases, we can apply the order property to individual items. By default, items have a value of 0, but we can use this property to also set it to a positive or negative integer value (-2, -1, 0, 1, 2).
```
#pond {
  display: flex;
}

.red {
 order: -4
}
```

### align-self:
It is like align-items, but for individual items to be pulled out and manipulated
```
#pond {
  display: flex;
  align-items: flex-start;
}

.yellow {
 align-self: flex-end;  /* The yellow item will align to the flex-end, the others will remain at the top. */
}
```

### flex-wrap: 
property, which spreads out elements and accepts the following values:
* nowrap: Every item is fit to a single line.
* wrap: Items wrap around to additional lines.
* wrap-reverse: Items wrap around to additional lines in reverse.

```
#pond {
  display: flex;
 flex-direction: column;
 flex-wrap: wrap;
}
```

### flex-flow
The two properties flex-direction and flex-wrap are used so often together that the shorthand property flex-flow was created to combine them. This shorthand property accepts the value of one of the two properties separated by a space.
* <flex-direction> <flex-flow>
```
#pond {
  display: flex;
 flex-flow: column wrap;
}
```

### align-content _(not align-items)_
You can use align-content to set how multiple lines are spaced apart from each other.
* flex-start: Lines are packed at the top of the container.
* flex-end: Lines are packed at the bottom of the container.
* center: Lines are packed at the vertical center of the container.
* space-between: Lines display with equal spacing between them.
* space-around: Lines display with equal spacing around them.
* stretch: Lines are stretched to fit the container.
* This can be confusing, but align-content determines the **spacing between lines**, while align-items determines **how the items as a whole are aligned within the container**. When there is only one line, align-content has no effect.
```
#pond {
  display: flex;
  flex-wrap: wrap;
  flex-direction: column-reverse;
  align-content: center;
}
```

