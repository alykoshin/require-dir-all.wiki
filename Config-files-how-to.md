# How to use require-dir-all to handle config files

Note: If you are interesting in solution, not in the problem :) you may [jump directly to the solution](#solution).

# Problem definition

If you are not using some config preprocessor like [nconf](https://www.npmjs.com/package/nconf) or [config](https://www.npmjs.com/package/config), most probably you are using `.js` or `.json` files. You may prefer `.js` for flexibility (ability to comment and to transform the values) or `.json` for their strictness.

At the beginning you may have only one config file, like this:

config.json:
```json
{
  "protocol": "http",
  "hostname": "localhost",
  "port": 8080
}
```

app.js:
```js
'use strict';

var express = require('express');
var http  = require('http');
var https = require('https');

var config = require('./config');

...
```

As your app evolves, your config is growing too:

config.json:
```json
{
  "client": {
    "protocol": "http",
    "hostname": "localhost",
    "port": 8080,
  },
  "server": {
    "http": {
      "port": 8080
    },
    "https": {
      "port": 8081,
      "cert": "./cert.pem",
      "key": "./key.pem"
    }
  }
}
```

At some point your single file appears to be too hard to manage. When you see that, you split the file into several smaller files, each for own functional part of application and put them into separated directory. You may also group configs into separated subdirectories:

./config/client.json:
```json
{
  "protocol": "http",
  "hostname": "localhost",
  "port": 8080,
}
```

./config/server/http.json
```json
{
  "port": 8080
}
```

./config/server/https.json
```json
{
  "port": 8081,
  "cert": "./cert.pem",
  "key": "./key.pem"
}
```

That means, you'll get several `require`s in your app files instead if just one `require` as it was before:

```js
...

# var config = require('./config');
var clientConfig = require('./client');
var httpConfig   = require('./server/http');
var httpsConfig  = require('./server/https');

...

var httpServer = http.createServer(app);        
httpServer.listen(httpConfig.port);

...
```

While files and directories names are follow application object naming conventions, you still need to manually match directory structure and file names to variables inside application.


# Solution

With `require-dir-all` you able to read all the `.json` and `.js` config files into single object with just one line:

```js
var config = require('require-dir-all')('config', {recursive: true}); 
```

It will read `config` directory into following object, with directories and base filenames as its keys:
```
config: {
  "client": {
    "protocol": "http",
      "hostname": "localhost",
      "port": 8080
  },
  "server": {
    "http": {
      "port": 8080
    },
    "https": {
      "port": 8081,
        "cert": "./cert.pem",
        "key": "./key.pem"
    }
  }
}
```

# Demo

You can find working demo example in `demo/config/`. 


# Notes

## Mixing `.js` and `.json` files

You may freely mix `.js` and `.json` files. The only limitation is that they must have different base names.

## Files and directories with the same name
As of latest package version on the moment of writing of this article, if you have subdirectory and single file with the same base names (excluding the exctension), the file content will overwrite the content of subdirectory. I.e. 
if you have `server/config.json` and `server.json`, `server.json` will won over `server/*`
Example:

```sh
$ ls -R
...
./config:
config.json  server

./config/server:
config.json  https.json
```

`./config/server.json` will hide `./config/server/http.json` and `./config/server/https.json`

## Properties of objects corresponding to subdirectories

The property for the config object corresponding to subdirectory may be set only to an object (i.e.underlying file). As example, it is not possible to have property named `config.server.prop` as `config.server` content is built based on directory. 
If you need to 

If this behaviour is not appropriate, please add a [feature request](https://github.com/alykoshin/require-dir-all/issues)