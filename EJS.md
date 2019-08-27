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

***

# GOOGLE BOOKS DEMO, using forms

```
//server.js

'use strict' 

const express = require('express')
const superagent = require('superagent')

const app = express();
app.set('view engine', 'ejs');
app.use(app.use(express.urlencoded({extended: true}));

const PORT = process.env.PORT || 3000;

app.get('/', newSearch);

app.post('/book-search', searchForBook);

//Route Handlers---------------------

function newSearch (request, response) {
 response.render('pages/index');
}

function searchForBook (request, response) {
 let url = `http://www.googleapis.com/books/` 
 if('request.body.search[0] === 'title'){
  const query = `+intitle:${'dune'}`
  url = url + query;
 } else {
    const query = `+inauthor:${'frank herbert'}`
    url = url + query;
   }
 
 superagent.get(url),then(result => {
  response.send(result.body);
 })
}

app.listen(PORT, () => console.log(`app is running on PORT number ${PORT}`));

```
```
index.ejs

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Document</title>
</head>
<body>
  <h1>Book Search APP</h1>

  <form action="" method="POST">
  <fieldset>
   <legend> Search by title or author </legend>
   <label>

   </label>
  </fieldset>
  </form>

</body>
</html>
```

### How do I get CSS to show up?
* Add a CSS link to index.ejs
* put style.css in public folder
* Add app.use(express.static('./public')) to server.js
in style.css

***


# EJS Partials
###### https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433

### What are partials and when do I want to use them?
* Partials make websites dynamic for tags you want to re-use across several pages of your site (Nav bar, footer, ect.)
* EXAMPLE: create a file named navbar.ejs that contains only HTML and lives in views/partials/ directory. Then in views/home.ejs put `<%- include('partials/navbar') %>`
* EXAMPLE: create a file named footer.ejs that contains only HTML and lives in views/partials/. Then in views/post.ejs put `<%- include('partials/navbar') %>`

***

# EJS Partials, Walk through Code lesson 7
###### https://www.youtube.com/watch?v=3_xEEH4fTEk&t=0s&index=7&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt

### Create 'partials' directory in 'views' directory then create file called 'onepartial.ejs'

### Go to layout.ejs
* <%- body %>
* <%- include('partials/onepartial') %>

### Go to onepartial.ejs
* `<h1>It is working.</h1>`
* nodemon
* refresh
* we should see text in browser.












