If you're using [Sweet.js](http://sweetjs.org/) you can take advantage of the macros defined in the wrapper library to make your code easier to read. I'd recommend also using the [sweet-fantasies $do macro](https://github.com/puffnfresh/sweet-fantasies/) and the [macro.operators](https://github.com/folktale/macros.operators) macros.

The wrapper library defines macros for configuring routes, which in the simplest form looks like this:

```js
var Express = require('wrapper.express')(require('express'))

var routes = $routes(Express) {
  get('/'): request => Future.of(someResponse)
  post('/:foo'): request => {
    return Future.of(someResponse)
  }
}
```

And this is expanded to the following:

```js
var routes = [
  Express.get('/', function(request) {
    return Future.of(someResponse)
  }),

  Express.post('/:foo', function(request) {
    return Future.of(someResponse)
  })
]
```

A more advanced usage would include the [destructuring binding](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/1.7#Destructuring_assignment_(Merge_into_own_page.2Fsection)), which allows you to easily get to some value in the `Request` object, and make it available to the handler function:

```js
var _ = Express
var routes = $routes(Express) {
  get('/user/:name/:repo'): {params:{name,repo}, query:{api_key}} => $do {
    if (isValid(api_key)) $do {
      user <- model.users.fromName(name);
      repo <- model.repos.search(user, repo);
      return _.sendJson(repo)
    } else 
      Future.of(_.sendJson({ error: 'Not authenticated' }))
  }
}
```