## underscoreToCamelCase
Change underscored string to the camel case.

**Parameters:** `$string`

**Example:**
```php
$string = 'lannisters_always_pay_their_debts';
$camelcase = Strings::underscoreToCamelCase($string);
```

**Result:** `LannistersAlwaysPayTheirDebts`

## camelCaseToUnderscore
Change camel case string to underscored.

**Parameters:** `$string`

**Example:**
```php
$string = 'LannistersAlwaysPayTheirDebts';
$underscored = Strings::camelCaseToUnderscore($string);
```

**Result:** `lannisters_always_pay_their_debts`

## removePrefix
If found prefix in string remove it.

**Parameters:** `$string`, `$prefix`

**Example:**
```php
$string = 'prefixRest';
$withoutPrefix = Strings::removePrefix($string, 'prefix');
```

**Result:** `Rest`

## removePrefixes
Removes prefixes defined in array from string.

**Parameters:** `$string`, `array $prefixes`

**Example:**
```php
$string = 'prefixRest';
$withoutPrefix = Strings::removePrefixes($string, array('pre', 'fix'));
```

**Result:** `Rest`

## startsWith
Method checks is string started from `$prefix`.

**Parameters:** `$string`, `$prefix`

**Example:**
```php
$string = 'prefixRest';
$result = Strings::startsWith($string, 'prefix');
```

**Result:** `true`

## endsWith
Method checks is string ended with `$suffix`.

**Parameters:** `$string`, `$suffix`

**Example:**
```php
$string = 'StringSuffix';
$result = Strings::endsWith($string, 'Suffix');
```

**Result:** `String`

## equalsIgnoreCase
Determines whether two strings contains the same data, ignoring the case of the letters in the strings.

**Parameters:** `$string1`, `$string2`

**Example:**
```php
$equal = Strings::equalsIgnoreCase('ABC123', 'abc123')
```

**Result:** `true`

## remove
Remove all occurrences of a substring from string.

**Parameters:** `$string`, `$stringToRemove`

**Example:**
```php
$string = 'winter is coming???!!!';
$result = Strings::remove($string, '???');
```

**Result:** `winter is coming!!!`

## appendSuffix
Add suffix to the string.

**Parameters:** `$string`, `$suffix = ''`

**Example:**
```php
$string = 'Daenerys';
$stringWithSuffix = Strings::appendSuffix($string, ' Targaryen');
```

**Result:** `Daenerys Targaryen`

## tableize
Converts a word into the format for an Ouzo table name. Converts 'ModelName' to 'model_names'.

**Parameters:** `$class`

**Example:**
```php
$class = "BigFoot";
$table = Strings::tableize($class);
```

**Result:** `BigFeet`

## escapeNewLines
Change new lines to `<br>` and convert special characters to HTML entities.

**Parameters:** `$string`

**Example:**
```php
$string = "My name is <strong>Reek</strong> \nit rhymes with leek";
$escaped = Strings::escapeNewLines($string);
```

**Result:** `My name is &lt;strong&gt;Reek&lt;/strong&gt; <br />\nit rhymes with leek`