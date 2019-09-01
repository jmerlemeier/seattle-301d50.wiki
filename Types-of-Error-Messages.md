## [Javascript Error Messages && Debugging](https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c)

#### Reference Errors
: when you try to use a variable that is not yet defined.
`console.log(foo) // Uncaught ReferenceError: foo is not defined`

* to avoid TDZ (Temporal Dead Zone) always declare the variable before any declaration is made.
`var newArray = [];` `let bananas = 'delicious';` 'const newListItem = $('laundry detergent')`

#### Syntax Errors
: usually missing comma or incorrect single or double quote.

#### Range Errors
```
//EXAMPLE: arrays cannot have negative length.
var foo= []
foo.length = foo.length -1 // Uncaught RangeError: Invalid array length
```

#### Type Errors
The TypeError object represents an error when a value is not of the expected type.

***

###### [MDN List of JS Errors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors)
