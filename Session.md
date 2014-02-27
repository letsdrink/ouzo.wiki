Session is facade for session handling. Session data is stored in files. Path can be set in configuration if you want to change your system's default ($config['session']['path']).

## Initializing session
To initialize session use:
```php
Session::startSession();
```
You don't need to call it if you use Ouzo Controllers - it is done automatically.
## Getting session variables by key
To get variable from session use:
```php
$value = Session:get('key');
```
## Getting all session variables
To get all session variables use:
```php
$array = Session:all();
```
## Setting session variables
To set variable in session use:
```php
Session::set('key', 'value');
```
Result is:
```
array(1) {
  'key' =>
  string(5) "value"
}
```
Set methods can be chained:
```php
Session::set('key', 'value')->set('another', 'value');
```
## Pushing session variables (arrays)
To add element to an array stored in session use:
```php
Session::push('key', 'value1');
Session::push('key', 'value2');
```
Result is:
```
array(1) {
  'key' =>
  array(2) {
    [0] =>
    string(6) "value1"
    [1] =>
    string(6) "value2"
  }
}
```
## Removing session variables
To remove variable from session use:
```php
$value = Session:remove('key');
```
## Checking if session variables exist
To check if variable exists in session use:
```php
$value = Session:has('key');
```
## Flushing session
To remove all variables from session just flush it:
```php
Session:flush();
```

All session handling methods (except of all and flush) supports nested keys e.g.
Session::set('key1', 'key2', 'value');
Session::get('key1', 'key2', 'value');
Session::push('key1', 'key2', 'value');
Session::has('key1', 'key2');
Session::remove('key1', 'key2');