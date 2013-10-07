## all
This method allow you call predicate at all of array elements, all must return `true` value.

**Parameters:** `array $elements`, `$predicate`

**Example:**
```php
$array = array(1, 2);
$all = Arrays::all($array, function ($element) {
	return $element < 3;
});
```

**Return:** `true`

## toMap
This method create associative array using key and value functions on array elements.

**Parameters:** `array $elements`, `$keyFunction`, `$valueFunction = null`

**Example:**
```php
$array = range(1, 2);
$map = Arrays::toMap($array, function ($elem) {
	return $elem * 10;
}, function ($elem) {
	return $elem + 1;
}); 
```

**Return:**
```
Array
(
    [10] => 2
    [20] => 3
)
```

## flatten

## findKeyByValue
This method search key in array using value as search parameter.

**Parameters:** `array $array`, `$value`

**Example:**
```php
$array = array(
	'k1' => 4,
	'k2' => 'd',
	'k3' => 0,
	9 => 'p'
);
$key = Arrays::findKeyByValue($array, 0);
```

**Return:** `k3`

## any
This method check predicate on all element in array, at least one of element must return `true`.

**Parameters:** `array $elements`, `$predicate`

**Example:**
```php
$array = array('a', true, 'c');
$any = Arrays::any($array, function ($element) {
	return is_bool($element);
});
```

**Return:** `true`

## first
This method return first array value.

**Parameters:** `array $elements`

**Example:**
```php
$array = array('one', 'two' 'three');
$first = Arrays::first($array);
```

**Return:** `one`

## last

## firstOrNull

## getValue

## filterByAllowedKeys

## filterByKeys

## groupBy

## orderBy

## mapKeys

## map

## filter

## toArray

## randElement

## combine
