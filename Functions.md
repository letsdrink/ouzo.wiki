Static utility methods returning closures.

## extractId
Returns a function object that calls `getId` method on its argument.

**Example:**
```php
$ids = Arrays::map($models, Functions::extractId());
```

## extractField
Returns a function object that returns a value of the given field of its argument.

**Parameters:** `field`

**Example:**
```php
$users = array(User::new(array('name' => 'bob')), User::new(array('name' => 'john')));

$names = Arrays::map($users, Functions::extractField('name'));
```

## extractFieldRecursively
Returns a function object that returns a value of the given nested field of its argument.

**Parameters:** `$fields`

**Example:**
```php
$object = new stdClass();
$object->field1 = new stdClass();
$object->field1->field2 = 'value';

$fun = Functions::extractFieldRecursively('field1->field2');
$result = $fun($object);
```
Returns: `'value'`.

**Example2:**
```php
$groupNames = Arrays::map($users, Functions::extractFieldRecursively('group->name'));
```
It can also call functions:
```php
$groupFullNames = Arrays::map($users, Functions::extractFieldRecursively('group->getFullName()'));
```


## identity
Returns a function object that always returns the argument.

**Example:**
```php
$fun = Functions::identity()
$result = $fun('bob');
;
```
Returns `bob`.

## trim
Returns a function object that trims its arguments.

## not
Returns a function object that negates result of supplied preficate.

**Parameters:** `$predicate`

**Example:**
```php
$isNotArrayFunction = Functions::not(Functions::isArray());
```

## isArray
Returns a function object (predicate) that returns true if its argument is an array.

## prepend
Returns a function object that prepends the given prefix to its arguments.

**Parameters:** `$prefix`

## append
Returns a function object that appends the given suffix to its arguments.

**Parameters:** `$suffix`

## notEmpty
Returns a function object (predicate) that returns true if its argument is not empty.

## notBlank
Returns a function object (predicate) that returns true if its argument is not blank.

## removePrefix
Returns a function object that removes the given prefix from its arguments.

**Parameters:** `$prefix`

## startsWith
Returns a function object (predicate) that returns true if its argument starts with the given prefix.

**Parameters:** `$prefix`

## toString
Returns a function object that calls `Objects::toString` on its arguments.

## compose
Returns the composition of two functions.

Composition is defined as the function h such that h(a) == A(B(a)) for each a.
**Parameters:** `$functionA`, `$functionB`

