Methods in FluentFunctions return instance of FluentFunction that contains all functions from [[Functions]].

```php
        $function = FluentFunctions::extractField('name')
            ->removePrefix('super')
            ->prepend(' extra')
            ->append('! ')
            ->surroundWith("***");

        $product = new Product(array('name' => 'super phone'));

        $result = Functions::call($function, ); //=> '*** extra phone! ***'
```