
ScribeJS is divided is 4 main modules :

- [Console2](#console2opt) : an extended console object
- [LogWriter](#logwriterrootpath) : an utility to save logs on disk
- [WebPanel](#webpanel) : a rich HTML logs explorer
- [ExpressLogger](#expresslogger) : an utility to logs all express request

It all starts by adding ScribeJS to your js file :

```javascript
require('scribe-js')();

var console = process.console;
```
Use this import if you don't need do configure anything. It will attach a new Console2 instance on `process.console` and create [basic loggers](#basic-loggers).

Or :

```javascript
var scribe = require('scribe-js')();
```
Use this import if you want to configure or custom something.

