# Intro to EJS, Walk through Code videos 1-5

## Overview
* Evaluate an injected variable
* Iterate/loop over an array of values
* If/Else Statements
* Layouts
* Partials

***

### Terminal commands
* npm init -y 
* npm install -S expressbody-parser cors ejs

***

### VS Code, server.js file
```
var express = require('express');
var bodyParser = require('body-parser');
var cors = require('cors');
var path = require('path'); //built-in core module for node, does not need to be installed.

var app = express(); //creating an instance of our server.

app.use(bodyParser()); //configure server to run everything through bodyParser.
app.use(cors()); //configure server to run everything through cors.

app.set('views', path.join(__dirname, 'views')); //setting views folder to handle our views.
app.set('view engine', 'ejs'); //create view engine and set it to 'ejs'

app.get('/', function(request, response) { //set get route for route directory.
 response.render('index');
});

app.listen(8000, function() {
 console.log("I am listening on 8000.")
});
```

***

### VS Code
* create directory called 'views'
* create file named index.ejs with `<h1>Hello World</h1>`

***

### Terminal
* node server.js //command
* go to brower set url to localhost:8000 //should see **Hello World**.

***

# How to inject a value into ejs view and how to evaluate it.

### VS Code, server.js, 
* response.render takes in 3 parameters: 'string of file name aka the view', object of local variables, callback (not used here).
```
app.get('/', function(request, response) { //set get route for route directory.
 response.render('index', {
 foo: 'bar'
});
});
```
### VS Code, index.ejs
* `<h1>Hello <%= foo %></h1>`

### Terminal
*run nodemon

### Browser
* Should show **Hello bar**

### Extras, index.ejs
* You can put inside image tag --> `<img src="<%= foo %>" alt="">`

### Extras, server.js
* You can put almost anything in for `'bar'`
* You can pass an array.


***


# How to iterate over an array value.

### VS Code, server.js
```
app.get('/', function(request, response) { //set get route for route directory.
 response.render('index', {
 people: [
  {name: 'Julie'},
  {name: 'Matt'}
 ]
});
});
```

### VS Code, index.ejs
```
<ul>
 <% for(var person of people) { %>
 <li><%= person.name %></li> //'=' is only used if we are evaluating something.
 <% } %>
</ul>
```
* Terminal, nodemon
* Browser, refresh and should see names with bullets as an unordered list.

***

# If/Else Statements
```
<ul>
 <% for(var person of people) { %>
  <% if(person.name === 'Julie') { %>
  <li>This is definitely <%= person.name %>!!!</li> 
  <% } else { %>
  <li>This is definitely NOT. This is <%= person.name %></li>
  <% } %>
 <% } %>
</ul>
```
 
# notes from lecture with Nicholas C.

* <%= .  this evaluates the javascript and prints the value onto the page.
```
//this sets the default view engine(used to render html) to be ejs.

app.set('view engine', 'ejs');

<ul>
 <li><%= 'mango' %></li>
 <li><%= myList[0] %></li>
 <%= for(var i = 0; i < myList.length; i++) { %>
 <li><%= myList[0] %></li>
<% } %>
</ul>
```

build route 'quantities' in server.js
```
//what file do you want to send? quantities.ejs
//How do I send my quantities array to me ejs? 

ANYTIME YOU SEE '%' you know you switched to javascript.
```
* [object Object] ---> a stringified object (not JSON). Means you accessed the object as a string.


