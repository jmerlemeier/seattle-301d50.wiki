# node.js

#### : "Node.js is a JS runtime built on Chome's V8 JS engine. Node.js uses an event-driven, non-blocking I/O model making it lightweight and efficient." -James Hibbard, 2018.

***

### Tools to automate the process of developing a modern JS app:
* _node.js_ allows a dev to run JS on a server. It is a backend technology.
* _npm_ is the package manager. We use it to install packages.
* _Google Chrome's V8 JavaScript Engine_ complies JS into machine code for local machine to read.

***

### Why node.js?
Everything that happens in node is event-driven - a reaction to an event. It is also asynchronous. This means that when a request comes in, node started processing it. If a blocking I/O operation occurs, node registers a callback before processing the next event. When the I/O operation finishes, the server executes the callback and continues working on original request. This is non-blocking behavior. This means node can handle a large number of simultaneous connections. 

Node is helpful when you need real-time interaction or collaboration. This is great for building APIs. 

Node is great because it speaks JSON. Devs can use "one syntax from browser to server to database." - James Hibbard, 2018. 

***

#### Additional Resources mentioned in reading
* [Node Downloads](https://nodejs.org/en/download/)
* [Comparison of JS linting tools](https://www.sitepoint.com/comparison-javascript-linting-tools/)
* [Beginner's Guide to npm](https://www.sitepoint.com/beginners-guide-node-package-manager/)
* [Intro to Gulp.js](https://www.sitepoint.com/introduction-gulp-js/)
* [ESLint](https://www.sitepoint.com/up-and-running-with-eslint-the-pluggable-javascript-linter/)
* [The Anatomy of a Modern JS App](https://www.sitepoint.com/anatomy-of-a-modern-javascript-application/)
* [How to Build a Node MVC app](https://www.sitepoint.com/node-js-mvc-application/)

![Node.js](file:///Users/julie/Desktop/Screen%20Shot%202019-08-18%20at%2010.29.49%20PM.png)