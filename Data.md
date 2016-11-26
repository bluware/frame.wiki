All components of frame use ```data object```. It help minimize code dublicates and reuse it in different implementation.

# Readable Abstraction
Namespace ``Frame\Data`` abstract class ``Readable``.
Current instance is base in ``data object component``. It use ``$data`` protected array property and implements ``\Iterator`` interface. Data object oriented for hash tables.

#### Get
```
$data->get('foo', null);
```
Similar ``$data->foo``. Second argument assign when key doesn`t exist in ```$data```

#### Check
```
$data->has('foo');
```
Similar ``isset($data->foo)``. Check of ``foo`` exist in ``$data``.

#### Keyword `to`
Extract ``$data`` as array.
```
$data->to('array');
```
Encode ``$data`` to ``json`` string.
```
$data->to('json');
```

#### Extract
Alias for ``$data->to('array')``.
```
$data->data();
```

Invoke using ``$data->to('array')``.
```
($data)();
```

#### Iterate
You can extract ``$data`` and than iterate array. Or use class iteration.
```
foreach($data as $key => &$value) {
    $value = ucfirst($value);
}
```

#### Sort
It use ``ksort`` function. 
```
$data->sort();
```

#### Diff
It use ``array_diff_assoc`` function. 
```
$data->diff([
    'foo' => 'bar'
]);
```

#### Intersect
It use ``array_itersect_assoc`` function.
```
$data->intersect([
    'foo' => 'bar'
]);
```

# Writable Abstraction
Namespace ``Frame\Data`` abstract class ``Writable``.
Current instance is extends by ``Readable`` and open methods for write into ``$data``.

#### Set
```
$data->get('foo', 'bar');
```
Similar ``$data->foo = 'bar'``.

#### Replace
It use ``array_replace`` function. 
```
$data->replace([
    'foo' => 'bar'
]);
```

#### Merge
It use ``array_merge`` function. 
```
$data->merge([
    'foo' => 'bar'
]);
```
#### Compact
When you call ``data()`` it return parent ``extract``. And when you use array as argument than it call ``replace()`` method. Similar with ``__invoke()``
```
$data->data([
    'foo' => 'bar'
]);

($data)([
    'foo' => 'bar'
]);
```

# Data
Namespace ``Frame`` class ``Data``.

Current instance is extends by ``Writeable``.
