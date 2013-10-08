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

**Result:** `lannisters_always_pay_their_debts'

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
**Parameters:**

**Example:**

**Result:**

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
**Parameters:**

**Example:**

**Result:**

## remove
**Parameters:**

**Example:**

**Result:**

## appendSuffix
**Parameters:**

**Example:**

**Result:**

## tableize
**Parameters:**

**Example:**

**Result:**

## escapeNewLines
**Parameters:**

**Example:**

**Result:**