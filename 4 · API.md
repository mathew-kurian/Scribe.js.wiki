
ScribeJS is divided is 4 main modules :

- [[Console2|4 · API : Console2]] : an extended console object
- [[LogWriter(|4 · API : LogWriter]] : an utility to save logs on disk
- [[WebPanel|4 · API : WebPanel]] : a rich HTML logs explorer
- [[ExpressLogger|4 · API : ExpressLogger]] : an utility to logs all express request

It all starts by adding ScribeJS to your js file :

```javascript
require('scribe-js')();

var console = process.console;
```
Use this import if you don't need do configure anything. It will attach a new Console2 instance on `process.console` and create [[basic loggers|4 · API : Scribe#basic-loggers]].

Or :

```javascript
var scribe = require('scribe-js')();
```
Use this import if you want to configure or custom something.

