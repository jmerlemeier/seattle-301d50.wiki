# Intro
* JS file
* Used to make pages dynamic
* Selects with CSS-style selectors

# How to use?
1. ADD jQuery `<script>` tag right before `</body>` . Look up latest version at [jQuery CDN](https://code.jquery.com/). 

```<script
  src="https://code.jquery.com/jquery-3.4.1.min.js"
  integrity="sha256-CSXorXvZcTkaix6Yvo6HppcZGetbYMGWSFlBw8HfCJo="
  crossorigin="anonymous"></script>
```

2. Select element using a CSS selector.
3. Do stuff: update the DOM tree, animate elements, loop through sets of elements.
4. Use Methods: handle events, .show()/.hide(), .addClass(), ect.

***

`$()`  <-- function that creates a jQuery object.

`$('li.hot')`   <-- the only parameter of this function is a css-style selector. 

`('li.hot').addClass('Complete')`  <-- jQuery Methods help you do something that that object.

***

# Why jQuery?
* Easy to use
* Add/Remove elements from the DOM tree
* Show/Hide Forms
* Handle Events
* Handle AJAX requests
* Cross-browser compatibility

***

## Some common selectors:
```
*   <-- selects all elements
parent > child
:nth-child(expr)
```

###### New jQuery ones
`:first`
`:odd`
`:hidden`
`:input`
`:radio`
`:image`
`:checked`


## Common Methods
```
.html()
.text()
.append()
.addClass()
.attr()
.filter()
.show()
.hide()
.fadeIn()
.animate()
.on()

EXAMPLE: $('li').html('Updated')  <-- Updates the content of the <li> to the text 'Updated'.
```

###### Chaining: 
`$('li[id="grocery"]').hide().delay(500).fadeIn(1400);`

***


# Change Content
```
$(function() {
  $('li:contains("walnut")').text('almonds');
  $('li.hot').html(function() {
   return '<em>' + $(this).text() + '</em>';
  });
  $('li#one').remove();
});
```

***

# Insert New Elements
1. Create new element
2. Use method to insert content
```
$(function() {
  $('ul').before('<p>Just Updated</p>');
  $('li.hot').prepend('+ ');
  const $newListItem = $('<li><em>gluten-free</em> soy sauce</li>');
$('li:last').after($newListItem);
});
```

# Working with Attributes
```
$(function() {
  $('li#three').removeClass('hot');
  $('li.hot').addClass('favorite');
  $('ul').attr('id, 'group')
})
```

***

# Using .each()
* Useful when you want to loop through each element in a section.
* The _parameter_ of .each() is a function.
* The function contains the statements you want to statements you want to run on EACH element.
* Use `this` or `$(this)` to access the current element when inside the function.
```
$('li').each(function() {
  let ids = this.id;
  $(this).append(' <em class="order">' + ids + '</em>');  
});
```
# Event Handling
```
$('li').on('click', function(event) {
  eventType = event.type;
});
```

#### Remember to load jQuery from a CDN (Content Delivery Network) in order for files to be served quickly.














