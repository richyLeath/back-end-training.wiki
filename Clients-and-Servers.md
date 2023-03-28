## Localhost

The localhost is like a domain name on the computer but has the following specification:
* Has ip address: 127.0.0.1
* This always references the host computer

## Port numbers
Like doors to a computer
Common one for local web development is 3000
* Use: localhost:3000

## Creating a server
Can use the http global module to create a server

This can be set to listen to a port and hostname (ip address), waiting for requests

First need to create the server, passing a callback which will listen for requests

```
const http = require('http');

const server = http.createServer((request, response) => {
  console.log('request made');
});
```

Then need to get the server to actually listen

```
server.listen(3000, 'localhost', () => {
  console.log('Listening for requests on port 3000.');
});
```

## The request object
The request object contains lots of information regarding the request.
* The method of the request e.g. GET PUT
* The url (this is the path after the IPADDRESS:PORT) e.g. localhost:3000_/about_

## The response object

To send back a response to client making the request

Set header content type

```
response.setHeader('Content-Type', 'text/html');
```

Put the data in the response e.g. html

```
response.write('<p>Hi there guys</p>');
response.write('<p>Hi again, surprised you are still here </p>');
```

End the response to send back the data.

```
response.end();
```

Can also send full html pages back


```
const fs   = require('fs');

fs.readFile('./Views/index.html', (err, data) => {
    if (err) {
      console.log(err);
      response.end();
      
    } else {

      // can pass data directly in the end method if only one thing to pass
      response.end(data);
    }  
  });
```

## Server side routing
Can setup simple routing on the server

```
let path = './Views/';

switch(request.url) {
  case '/': 
    path += 'index.html';
    break;
    
  case '/about':
    path += 'about.html';
    break;

  default: 
    path += '404.html';
    break;
  }

  fs.readFile(path, (err, data) => {
    if (err) {
      console.log(err);
      response.end();
      
    } else {
      response.end(data);
    }
```

## Some Status Codes
* 200 - OK
* 301 - Resource moved
* 404 - Not found
* 500 - Internal server error

Some range of codes
* 100 - informational responses
* 200 - success codes
* 300 - codes for redirects
* 400 - user or client error codes
* 500 - server error codes

To set the status code

`response.statusCode = 404;`

## Redirects

You can setup a response so if a url is put in, it can redirect to another url e.g. if you had changed a url and people still used the old one.
Need to set the statusCode to 301 and set the header Location to redirect to another path/url.

```
case '/about-me':
        
        response.statusCode = 301;
        response.setHeader('Location', '/about');
        response.end();
        break;  
```

