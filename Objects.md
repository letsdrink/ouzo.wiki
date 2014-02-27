Helper functions that can operate on any php Object.


## toString
Returns a string representation of the given object.
If the given object implements `__toString` method it will be used.

**Parameters:** `$var`

**Example:**
```php
Objects::toString('string'); //=> "string"
Objects::toString(null); //=> null
Objects::toString(1); //=> 1

Objects::toString(array('a', 1)); //=> ["a", 1]

Objects::toString(array('key' => 'value1', 'key2' => 'value2'));
//=> [<key> => "value1", <key2> => "value2"]


$object = new stdClass();
$object->field1 = 'field1';
$object->field2 = 'field2';

Objects::toString($object);
//=> stdClass {<field1> => "field1", <field2> => "field2"}
```

**Result:** `true`