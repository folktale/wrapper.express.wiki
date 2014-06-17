The focus of the wrapper library is on the handling of requests and responses, which is the bulk of Express applications. For this, all route handlers are reifed into a `Route` component, which has the following type:

```hs
Route :: method:String
       , spec:String|RegExp
       , handler:(Request → Future[Error, Response])
```

The `method` should be one of the HTTP verbs supported by `Node.js`, typically this is `GET`, `POST`, `PUT`, `DELETE`, etc. (the case doesn't matter).

The `spec` should be an [Express route spec](http://expressjs.com/4x/api.html#app.VERB), which is generally a string in the form `/foo/:variable/bar` or a regular expression.

Finally, the `handler` should be a function that takes in an Express `Request` object, and returns a Future containing either an `Error` or a `Response` object.

## Responses

The Response object determines how the wrapper will send the information back to the client who made the request. Having the handler return a single Response object as opposed to giving it a mutable object that can do side-effects everywhere. This makes it safer, more composable, and easier to reason about.

A response can be one of three things:

  * __A redirect__: 
    ```hs
    Redirect(url: URL)
    ```

    This redirects the user to a different URL. You can pass anything that can be converted to a String (including Strings, obviously). For building URLs dinamically, you should strongly consider using something like [net.uri](http://github.com/folktale/net.uri), to do so safely.

  * __Rendering a view__:
    ```hs
    Render(view: Path, options: Object)
    ```

    This renders a view and sends the result to the client.

  * __Sending some content__: 
    ```hs
    Send(status: Int, headers: { String → String }, body: Content)
    ```

    This sends some content to the client. You need to give the HTTP status of the response, and the Headers that should be sent down, and some `Content`. Currently the wrapper supports `Text(a)` values, which will send anything as a plain string, `Buffer(a)` values, which will send the contents of a Node [Buffer](http://nodejs.org/api/buffer.html) object, and `Value(a)`, which will send any JavaScript value as JSON (with the correct headers).


## Wrapping handlers

The `wrap(wrapper, route)` function allows one to construct a new route where the handler is transformed by the `wrapper` function. It can be used for things like enforcing that a user is authenticated before accessing a group of routes, or logging the time that a handler took to generate a response:

```js
var routes = [
  Express.get('/', function(req) {
    return Future.of(Express.success('Hello'))
  })
]

var auth_routes = routes.map(function(route) {
  return Express.wrap(function(handler) { return function(request) {
    if (request.session.isAuthenticated)
      return handler(request)
    else
      return Future.of(Express.send(401, {}, Express.text('Forbidden')))
  }}, route)
})

var logged_routes = routes.map(function(route) {
  return Express.wrap(function(handler) { return function(request) {
    var started = new Date
    var result  = handler(request)
    var time    = new Date - started
    console.log(request.method + ' ' + request.url + ': ' + time + 'ms')
    return result
  })
})
```