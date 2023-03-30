## What is Middleware
Any code that sits on the server and is executed between the request and response.

Can use app.use() to run the middleware code.

Can have multiple functions that run before the response.
e.g.
app.use(funcA)
app.use(funcB)
app.use(funcC)

An app.get is also middleware, it will just cause the response to occur.

app.use(funcA)
app.get('/', func);

Order of middleware is important because if a get sends a response, middleware functions after this will not be executed.

## adding middleware

Can add middleware byusing use. Must use the next function after to ensure it goes on to the next function, which can be added as a parameter

```
app.use((req, res, next) => {
  
  console.log('New request made');
  console.log('host:', req.hostname);
  console.log('path:', req.path);
  console.log('method:', req.method);
  next();
})

app.use((req, res, next) => {
  
  console.log('Next bit of middleware');
})

app.get('/', (req, res, next) => {
  res.sendFile('/Views/index.html', { root: __dirname });
});
```

## Third party middleware

### morgan - logging middleware
This will log requests, can set different value e.g. 'dev', 'tiny' for different logging outputs.

npm install morgan

```
const morgan = require('morgan');

app.use(morgan('dev'));
```

## Express middleware

### static

This can be used to set a directory up that will be available for clients to access files held within

Example:
Create a style sheet e.g. styles.css and put it in a public folder

```
body {
  background: green;
}
```
Set the style sheet to be used from the html file
`<link rel="stylesheet" href="/styles.css" />`

In your code, use the middleware to set public folder to be available to clients

`app.use(express.static('public'));`

