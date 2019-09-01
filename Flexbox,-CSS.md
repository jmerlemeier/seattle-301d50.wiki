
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






