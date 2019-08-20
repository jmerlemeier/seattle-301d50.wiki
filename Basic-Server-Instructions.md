# Basic Server : restart server every time you make a change!
Thanks to: Sharina Stubbs

Here’s code from the first round of server making today. It has commented out code, because I wrote down all the steps Nicholas took to sort through the project to get the logic right. 

The second bit of code is the second round of server-making-code for City-Explorer. It has comments about what needs to be downloaded to make a server project work. Hope that helps. Let me know if you have any questions!

FIRST, LENGTHY ROUND OF MAKING A SERVER:

'use strict';
 
//const express = require('express');
 
//const app = express(); //
//console.log(express);
 
//app.listen(3009); // hardcoding in port to make sure it runs right now, so lets make the port weird.
 
// the above should fire up an empty app, that is a basic basic server. Will see error that says, Cannot find module Express. In terminal, do 'npm install express'
// server.js + package-lock.json + node_modules now exist in the project folder.
// package-lock makes sure versions of files stay the same. If it jumps to version 4, the code might break.
 
// now, run: node server.js in terminal
 
// console.log express, and type into terminal: 'node server.js'
// express - This tells us express is an application-creater. It creates applications. Our app is called app.
 
// Now, replace the hard coded port with a better way of doing it...
//const PORT = 3009;
 
//app.listen(PORT, () => console.log(`App started up on port ${PORT}`));
// now, run: node server.js in terminal. This is the one chance to see what might be wrong in the server, by the way. It should show "App started up on port 3009"
 
// Next, replace the port above with with the preferred way of doing it, where it's not hardcoded. But, I've not told my terminal window anything.
 
// const app = process.env.PORT;
 
//app.listen(PORT, () => console.log(`App started up on port ${PORT}`));
 
//Type in env to terminal. This will be for a local environment.
// To assign the port, type into terminal: "export PORT=3001" ... but this means the developer has to manage the port.
// now, run: node server.js in terminal.
 
// Instead, we write a .env file to manage ports! AND, we need a package to allow for reading a local env.
////////////////////////////////////////////
 
 
const express = require('express');
require('dotenv').config();
 
const app = express();
 
// We access env variables using process.env.VARIABLENAME
const PORT = process.env.PORT;
console.log(process.env.nicholas);
 
//Routes:
app.get('/dani-california', (request, response) => { // /dani-california could be bananas
   response.send('dani rocks') // sends data to person asking
});
 
app.get('/cool-students', (request, response) => {
   response.send(['Sharina Stubbs, Razzle Stubbs']);
})
 
app.get('/random-num-obj', (request, response) => {
   const randomNumber = Math.random() * 99;
 
   response.send({
       number: randomNumber
   })
})
 
 
app.listen(PORT, () => console.log(`App started up on port ${PORT}`));
 
// npm init on terminal to make a package.json file! It looks for any dependencies like express.
// In terminal: "npm install -S dotenv express"
// Now, package.json should have dotenv and express!
 
// type in node server.js in terminal, and bam! It works!
 
// Next, add in routes, on line 49.
// Then, start server again with node server.js, and go to chrome, and type into url: http://localhost:3001/dani-california
 
 
// Web response cycle:
// The code lives at the app, or the extension of the server, in the port too.
// What it does? - whatever is inside the curly braces or brackets, in this case that is.
// What makes it fire? - it's a frontend request, aka a client request.
 
 

SECOND, LESS LENGTHY ROUND OF MAKING A SERVER  - For City- Explorer

// linter and such files
// npm init -y
// npm install -S express dotenv
// touch .env
// install another package: npm install -S cors (to bypass security issues)
// start coding by typing in nodemon to terminal
// [nodemon] to restart at any time, enter `rs`
 
// THE BUILD OF THE WORKING SERVER:
'use strict';
 
const express = require('express');
const cors = require ('cors');
require('dotenv').config()
 
const app = express();
app.use(cors());
 
const PORT = process.env.PORT;
 
app.get('/location', (request, response) => {
   // copy paste initially from trello to make sure the following code works
   // const x = {
   //     "search_query": "seattle",
   //     "formatted_query": "Seattle, WA, USA",
   //     "latitude": "47.606210",
   //     "longitude": "-122.332071"
   //   }
   //response.send(x);
// the search query will be found from the front end
 
   try{
 
   const geoData = require('data/geo.json');
 
   const searchQuery = request.query.data;
 
   const formattedQuery = geoData.results[0].formatted_address;
   const lat = geoData.results[0].geometry.location.lat;
   const lng = geoData.results[0].geometry.location.lng;
 
 
   const formattedData = { // <----------------- this could be a constructor function!
       search_query: searchQuery, //given
       // the following values exist in my geoData! Remember to minimize
       formatted_query: formattedQuery,
       latitude: lat,
       longitude: lng
   }
 
   response.send(formattedData);
 
   } catch(error) {
       console.error(error);
       response.send(error.message);
}
  
})
 
app.listen(PORT, () => {console.log(`app is up on PORT ${PORT}`)}); // note that it works without the arrow function, but it's not appropriate, nor will it work everywhere.
 
 
// INTO CITY EXPLORER WEBSITE: https://codefellows.github.io/code-301-guide/curriculum/city-explorer-app/front-end/
// http://localhost:3000
 
// Will have to make JSON data to look like example data
