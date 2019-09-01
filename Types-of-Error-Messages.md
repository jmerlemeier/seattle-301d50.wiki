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

***

## Debugging
1. Easiest way it to console.log() the variables you want to check.
2. You can add breakpoints or debugger statements.

#### Let's look at this code...
```

(function testing(){
  var obj = { add: add };

  function add(a, b) {
    var result = a + b
    return result.split('')
  }
  var stringResult = obj.add("1", "2") // stringResult becomes "12"
  var numberResult = obj.add(1, 2) // numberResult is never set, an error is thrown
})()

```
1. testing is automatically called since it’s an _IIFE_ (immediately Invoked Function Expression);

2. obj variable is declared with the function add.

3. the function add is called from the obj variable with two strings has parameters, they are added which makes them “12” in this scenario and then split is called before returning [“1”, “2”];

4. the function add is called again, this time with number, the values are added making it 3 but then, _split (which is not available for number type variables) is called which makes an error being thrown_;

### Adding a debugger statement:
```
(function testing(){
  var obj = { add: add };

  function add(a, b) {
    var result = a + b
    _**debugger;**_
    return result.split('')
  }
  var stringResult = obj.add("1", "2") // stringResult becomes "12"
  var numberResult = obj.add(1, 2) // numberResult is never set, an error is thrown
})()
```
"In this case it’s not a long call stack but you can start to see why it is useful, you know the function add was executed in line 14, with what parameters (which you an see in the scope below the call stack) and you can evaluate whatever will well you at that point in the console, in this case evaluation result.split(‘’) would show you that the result being returned would be [“1”, “2”].

If you press continue the call stack will show the changes, this time add being called in line 15 instead of 14 with numbers instead of strings, try and evaluate result.split(‘’) at this point and an error should be thrown."

***

### Error Handling
* Utilize try…catch block
```
(function testing(){
  function add(a, b) {
    try {
      var result = a + b
      return result.split('')
    } catch (error) {
      console.error('add went wrong ->', error)
      return [] // default value
    }
  }
  var stringResult = add("1", "2")
  var numberResult = add(1, 2)
})()
```

***

### Avoid runtime errors
* Utilize eslint