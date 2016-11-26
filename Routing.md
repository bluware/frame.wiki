## Matching

Support methods : ``get``, ``post``, ``put``, ``delete``, ``del``, ``cli``, ``deny``.

**Manual matching**

```
# GET / 
$router->match('get', '/', 'Ctrl@get');

# POST   /blog 
# DELETE /blog 

$router->match(['post', 'delete'], '/', 'Ctrl@post_or_delete');
```

**HTTP**

```
$router->get('/', 'Ctrl@get');
$router->get('/', 'Ctrl@get');
$router->get('/', 'Ctrl@get');
```

**Console**

**Denies**