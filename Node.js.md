## Global
Node.js uses a global object called 'global' to provide common routines and properties. This replaces the 'window' object in browser javascript.
Note: You can call these functions directly, you don't need to add global (although you can). 

Example uses:

1. Set Timeout/Interval

```
global.setTimeout(() => {
   console.log("In the timeout");
   clearInterval(inter);
 }, 6000);

const inter = setInterval(() => {
   console.log("In the interval");
 }, 2000);
```
2. Showing the directory and filename

```
console.log(__dirname);
console.log(__filename);
``` 

## modules
Can divide code up in to different files, then export functions/properties so other files can make use of them.

Use _module.exports_ to export what needs exporting

**people.js**
```
const people = ['Rich', 'Doug', 'John'];
const ages = [10, 20, 34];

module.exports = {
  people,
  ages};
```

Use _require('path to file');_

**people-user.js**
```
const {people : thePeople,
       ages} = require('./people');

console.log(thePeople);
console.log(ages);
```