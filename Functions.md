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

**Parameters:** `fields`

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























## all
Returns true if every element in array satisfies the predicate.

**Parameters:** `array $elements`, `$predicate`

**Example:**
```php

```

**Result:** `true`