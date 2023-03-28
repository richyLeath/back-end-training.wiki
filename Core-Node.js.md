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

Can also access built in modules such as os, which provides info on the operating system.

```
const os = require('os');
console.log(os.homedir(), os.hostname(), os.platform());
```



Use _require('path to file');_

**people-user.js**
```
const {people : thePeople,
       ages} = require('./people');

console.log(thePeople);
console.log(ages);
```

## Filesystem

Can use the fs global module to provide functions to help with accessing and modifying the filesystem

```
const fs = require('fs');
```

Read file

```
fs.readFile('./Files/blog1.txt', (error, data) => {
  if (error) {
    console.log(err);
  }

  console.log(data.toString());
});
```

Writing files

```
fs.writeFile('./Files/blog2.txt', 'Alright there boss', () => {
  console.log('file was written');
});
```

Directories

```
if (!fs.existsSync('./assets')) {
  fs.mkdir('./assets', (err) => {
    if (err) {
      console.log(err);
    }

    console.log('folder created');
  });
} else {
  fs.rmdir('./assets', (err) => {
    if (err) {
      console.log(err);
    }

    console.log('folder deleted');
  });
}
```

Deleting files

```
if (fs.existsSync('./Files/deleteme.txt')) {
  fs.unlink('./Files/deleteme.txt', (err) => {
    if (err) {
      console.log(err);
    }

    console.log('Deleted item');
  });
}
```

## Streams and Buffers

Can stream data from a data source, so it is a continuose stream of data, divided in to buffers

Can both read from a stream and write to a stream, can also directly pipe from a read stream to a write stream

```
const fs = require('fs');

const readStream = fs.createReadStream('./StreamFiles/blog3.txt', {encoding: 'utf-8'});
const writeStream = fs.createWriteStream('./StreamFiles/blog4.txt');

readStream.on('data', (chunk) => {

  console.log('-----------------NEW CHUNCK-------------------------------------');
  console.log(chunk);

  writeStream.write('\n =============================== SAVED CHUNCK =============================');
  writeStream.write(chunk);
});

// Piping
readStream.pipe(writeStream);
```

