## Localhost

The localhost is like a domain name on the computer but has the following specification:
* Has ip address: 127.0.0.1
* This always references the host computer

# Port numbers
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
