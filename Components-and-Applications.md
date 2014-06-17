The `wrapper.express` library works with the notion of Components. Components are first-class representations of **parts** of your application, such that you can pass them around, abstract over them, and manipulate them freely, before you assemble them all to create one or more applications.

A component may be one of five things:

  + __A configuration parameter__: 
    ```hs
    Setting(name: String, value: Any)
    ``` 

    Defines some `express` configuration. This will be handled as [app.set(name, value)](http://expressjs.com/4x/api.html#app.set) once assembled in an application.

  + __A local object__:
    ```hs
    Locals(value: Object)
    ```

    Defines data that is shared by all views rendered in the application. See [app.locals](http://expressjs.com/4x/api.html#app.locals)

  + __An engine definition__:
    ```hs
    Engine(extension: String, engine: (Path, Object, (Error, String → Void) → Void))
    ```

    Defines a new rendering engine for the given file extension. See [app.engine()](http://expressjs.com/4x/api.html#app.engine)

  + __A plugin__: 
    ```hs
    Plugin(path: String, handler: (Request, ExpressResponse, (Void → Void) → Void))
    ```

    Defines some `express` plugin. This will be handled as [app.use(path, handler)](http://expressjs.com/4x/api.html#app.use) once assembled in an application.

  + __A route definition__: 
    ```hs
    Route(method: String, spec: String|RegExp, handler: (Request → Response))
    ```

    Defines a route handler for an express application. This will be handled as [app.METHOD(spec, handler)](http://expressjs.com/4x/api.html#app.VERB) once assembled in an application.

You assemble these components using the `create(components: Array[Component])` function, which will give you back a proper express application. The components will be installed in the order they appear in the Array, remembering that components that appear first will have precedence in handling the requests for the routes they're bound.

To run a server after assembled, you can use Express's `listen` method, the wrapper's `listen` function (which will give you an object with a `close()` method and an `address: { address: String, port: Int }` field), or Node's `http` and `https` modules:

```js
var Express = require('wrapper.express')(require('express'))
var app = Express.create(componentArray)

// using Express's `listen` method;
app.listen(8080)

// using the wrapper's `listen` function
Express.listen(8080, app).fork(
  function(e){ throw e }
, function(server){ 
    console.log('Server started on port: ' + server.address.port)
})

// Using Node's http/https module
var http  = require('http')
var https = require('https')

http.createServer(app).listen(80);
https.createServer(options, app).listen(443);
``` 