## Express can be used to help with the routing on the server side

npm install express

To then setup to respond to the client entering a url e.g. 3000

```
// get the express app function
const express = require('express');

// express app
const app = express();
console.log('listening');

// listen for requests
app.listen(3000);

app.get('/', (req, res) => {
  res.send('<h1>DEFAULT PAGE</h1>');
});
```

To setup to respond with an html page 

```
app.get('/', (req, res) => {
  res.sendFile('/Views/index.html', { root: __dirname });
});
```

And with an added path e.g. localhost:3000/about

```
app.get('/about', (req, res) => {
  res.sendFile('./Views/about.html', { root: __dirname });
});
```

To allow the redirecting from a path to another path

```
// redirects
app.get('/about-us', (req, res) => {
  res.redirect('/about');
});
```

And to return an error page if they try to access a path that hasn't been setup for

Note: This needs to be at the end because the handling of requests occurs in order e.g. look for /, look for /about, look for /about-us. If all the know paths are handled, the 404 error can be placed last as a catch all.

Need to explicitly add on setting the status e.g. status(404)

```
// 404 page
app.use((req, res) => {
  res.status(404).sendFile('./Views/404.html', { root: __dirname });
});
```