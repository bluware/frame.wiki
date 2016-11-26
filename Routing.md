# Handlers

Routing matches can handle by any way. You can use ``\Closure`` or string expression ```Controller@method```. Also you can use ``callable`` var as request handler. 

##### Closure example:
```
$handler = function() {
    return 'hello';
};
```
##### Expression example:

Expression of ``Ctrl@make`` equal ``(new Ctrl)->make()``;

```
$handler = 'Ctrl@make';
```

##### Middleware example:

Handler ``must return`` any response. When response equal ``null`` than current handler will be skipped.

```
$handler = function($num) {
    ++$num;
};

$handler = function($num) {
    return $num;
};
```

Response on similar route pattern will equal ++$num;

# Matching
Matching allow use ``get``, ``post``, ``put``, ``delete``, ``del``, ``deny``, ``cli`` methods. Last one used only when ``sapi = 'cli'``. 

##### Global matching
```
# GET(/) 
$router->match('get', '/', 'Ctrl@make');

# POST(/) and DELETE(/)
$router->match(['post', 'delete'], '/', 'Ctrl@make');
```

##### HTTP methods
```
# GET && POST && PUT && DELETE
$router->any('/', 'Ctrl@make');

# GET
$router->get('/', 'Ctrl@make');

# POST
$router->post('/', 'Ctrl@make');

# PUT
$router->put('/', 'Ctrl@make');

# DELETE
$router->delete('/', 'Ctrl@make');

# DELETE
$router->del('/', 'Ctrl@make');

# GET && POST && PUT && DELETE
$router->deny('*', 'Ctrl@deny');
```

##### CLI Methods

```
# CLI
$router->cli('make', 'Ctrl@make');
```

# Binding
##### Static binding
```
$router->get('/help', function() {
    return 'It http help response.';
});

$router->cli('help', function() {
    return 'It console help response.';
});
```

##### Param binding
```
$router->get('/:locale', function($locale) {
    return $locale;
});
```
```
$router->cli('help :locale', function($locale) {
    return $locale;
});
```

##### Param skipping
```
$router->get('/:?/:id', function($id) {
    return $id;
});
```
```
$router->cli('help :? :id', function($id) {
    return $id;
});
```

##### Not required expression
```
$router->get('/[:locale/]', function($locale = 'en') {
    return $locale;
});
```

##### Enum expression
```
$router->get('/en|en-us[/]', function() {
    return 'You choose engish language!';
});
```

# Priority

Priority can resolve conflict with execution queue. When it lower than route will executed faster.

Default ``$priority`` is ``50`` units. For ``deny()`` method priority is ``$priority + 49``. For global pattern ``deny('*')`` priority is ``199``.

##### Change priority
```
$router->get('/:id', 'Ctrl@make', 55);
```

# Group

Group extension allow to change pattern prefix, namespace prefix, aspect binding.

##### Group example
```
$router->group([
    'prefix'    => '/api/:version', 
    'namespace' => 'Api'
], function($router) {
    $router->get('/help[/]', 'Ctrl@help');
});
```
Pattern is ``/api/:version/help[/]`` and handler ``Api\Ctrl@help``
