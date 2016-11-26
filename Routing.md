### Handler support

Closure support:

```
$handler = function() {
    return 'hello';
};
```

'Controller@method' support:

```
$handler = 'Ctrl@make';
```

Which mean:
```
$handler = (new Ctrl)->make();
```

**Manual matching**

```
# GET / 
$router->match('get', '/', 'Ctrl@hello');

# POST   /blog 
# DELETE /blog 

$router->match(['post', 'delete'], '/', 'Ctrl@hello');
```

**HTTP**

```
$router->get('/', 'Ctrl@hello');
$router->post('/', 'Ctrl@hello');
$router->put('/', 'Ctrl@hello');
```

**Console**

**Denies**