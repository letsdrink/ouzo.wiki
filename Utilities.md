# Arrays

## all

This method allow you call predicate at all of array elements, all must return `true` value.

```php
$array = array(1, 2);
$all = Arrays::all($array, function ($element) {
	return $element < 3;
});
```
