To get started, you'll need [Node.js](http://nodejs.org/) 0.10.x or above, and NPM properly set up.

Create a new project:

```shell
$ mkdir hello-world
$ cd hello-world
```

Install [express@4.x](http://github.com/visionmedia/express), [wrapper.express](http://github.com/folktale/wrapper.express), and [data.future](http://github.com/folktale/data.future) as dependencies. You'll need `data.future` for wrapping the responses, since every handler is a function of type `Request → Future[Error, Response]`;

```shell
$ npm install express@4.x wrapper.express data.future
```

Finally, create an `hello.js` file that will setup and run the server:

```js
// The wrapper.express library expects you to pass an `express`
// module as parameter, so it can be wrapped. This allows one to
// work with different express versions.
var Express = require('wrapper.express')(require('express'))

// We also require the `data.future` library so we can return responses
// from the handlers.
var Future = require('data.future')

// Then we define some aliases for the methods in Express
var get      = Express.get
var redirect = Express.redirect
var success  = Express.success

// Finally we define the routes our application will handle. A
// server is built from several different Components, which are
// all installed (and tried) in order. Components can be settings,
// plugins or routes.
var routes = [
  get('/', function(request) {
    return Future.of(redirect('/World'))
  }),

  get('/:name', function(request) {
    return Future.of(success('Hello, ' + request.params.name))
  })
]

// Lastly, we construct an express application with the components we've
// previously defined:
var app = Express.create(routes)

// And we can bind it to some port and start receiving requests:
Express.listen(8080, app).fork(
  function(error)  { throw error }
, function(server) { 
    console.log('Server started on port: ' + server.address.port) }
)

// Like Express, you can also run the server by using Node's
// `http` and `https` modules.
```

Finally, run the server with Node:

```shell
$ node hello
```

Try accessing <http://localhost:8080/> and <http://localhost:8080/Amazing%20Person> :)