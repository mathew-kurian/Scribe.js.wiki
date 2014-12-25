
# WebPanel

An express router that served an HTML logs explorer.

![webPanel demo gif](https://github.com/bluejamesbond/Scribe.js/blob/master/__misc/webPanelDemo.gif)

**Example** :

```javascript
var scribe = require('scribe')(),
    app    = express();

app.use('\logs', scribe.webPanel());

app.listen(8080);
```

See :

- [`/examples/webPanel.js`](https://raw.githubusercontent.com/bluejamesbond/Scribe.js/master/examples/webPanel.js)
- [`/examples/webPanel_auth.js`](https://raw.githubusercontent.com/bluejamesbond/Scribe.js/master/examples/webPanel_auth.js) where the webPanel is protected by a basic HTTP authentification.
