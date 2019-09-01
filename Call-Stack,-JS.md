### According to [MDN](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)...

"A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc."

* When a script calls a function, the interpreter **adds it to the call stack** and then starts carrying out the function.
* Interpreter ignores all functions until it reaches the first invocation. 
* Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
* When the current function is finished, the interpreter **takes it off** the stack and resumes execution where it left off in the last code listing.
* We start with an empty Call Stack, and whenever we invoke a function, it is automatically added to the Call Stack, after executing all of its codes, it is automatically removed from the Call Stack. At the end, we ended up with an empty stack too.
* "stack overflow" error: when the stack takes up more space than it had assigned to it.

***

### [Understanding the Javascript Call Stack, Charles Freeborn](https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/)

* Synchronous: the Call Stack executes functions one-at-a-time.
* It manages function invocation (call) using LIFO, last-in first-out.











