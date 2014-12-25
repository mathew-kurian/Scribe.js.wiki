#HelloWorld

The following is the most rudimentary example of Scribe.

```js
require('scribe-js')(); //loads Scribe

var console = process.console;

// With log(...)
console.log("Hello World!");

// Now with other pipes
console.info("Hello World!");
console.error("Hello World!");
console.warning("Hello World!");

// Now with an Object
console.log({
    hello : "world"
});

//Now with context
console.tag("Demo").time().file().log("Hello world");
```

#Express

Scribe provides integration with the Express.js framework. The following line of code will log and pretty print each incoming request to the server.

```js
app.use(scribe.express.logger()); //Log each request
```

#WebPanel

To enable the Scribe online log viewer, you must attach the webpanel to an Express `app` object as shown below. Once completed, you can go access the webpanel at `http://<yourdomain>.com/logs`.

```js
app.use('/logs', scribe.webPanel());
```

#More Examples
Visit [/examples](https://github.com/bluejamesbond/Scribe.js/tree/master/examples) to see more detailed examples. You will also be able to run each of these examples on your computer easily. This can be done by accessing the folder on Terminal or Command Prompt and just typing: `node <example-name>.js`.


