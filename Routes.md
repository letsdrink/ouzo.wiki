# Concept of routings
When your application receives some request e.g.:

```
GET /users/12
```

it need to match correct controller and action with parameters. This case can be serve by the following route rule:

```php
Route::get('/users/:id', 'users#show');
```

This request will be dispatched to the `users` controller's and `show` action with `[id => 12]` in `params`.

# Basic types of the routing

## GET route

```php
Route::get('/users/add' 'users#add');
```

HTTP request method must be `GET`, then router find `users` controller and `add` action.

## POST route

```php
Route::post('/users/create' 'users#create');
```

HTTP request method must be `POST`, then router find `users` controller and `create` action. POST parameters are also available in `$this->params`.

## Any route

```php
Route::any('/users/show_items' 'users#show_items');
```

HTTP request must be one of `GET` or `POST`.