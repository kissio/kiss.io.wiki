# Installing kiss.io

In order to install kiss.io, you have to make sure first that you have Node.js v4.0 or above AND npm v2.14.2 or above installed on your computer.

**You can check it by running the following commands in your cmd:**  
```bash
$ node -v
$ npm -v
```

Minimal requirements should print
```bash
v4.0.0
2.14.12
```

**If you don't have Node.js/npm installed**, go to the [Node.js foundation website](https://nodejs.org) and choose the right download-wizard suitable for you (it will also install npm for you).

### npm
To download and save **kiss.io** to your project's `package.json`, run:  
```bash
$ npm install kiss.io --save
```

To download and install **kiss.io** globally on your computer for testing purposes, run:  
```bash
$ npm install kiss.io --global
```

Then require 'kiss.io' in your project:
```javascript
var kiss = require('kiss.io');
```

Everything should go smoothly from now on.