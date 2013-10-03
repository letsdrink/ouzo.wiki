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

## Allow all route

```php
Route::allowAll('/api', 'api');
```

This type of the route give possibility to call any action in `api` controller without specify request method. E.g. fitting requests will be:

* `GET /api/method1`
* `POST /api/method2`
* `DELETE /api/method3`

# Route parameters

In _Ouzo_ you can use parametrized URLs.

```php
Route::get('/users/show/id/:id/name/:name' 'users#show');
```

This route provide mapping between HTTP verbs to controller and action. Parameters will be available in `$this->params` as map - `[id => value, name => value]`. E.g.:
`GET /users/show/id/12/name/John` will dispatch to `users` controller, `show` action and map of parameters `[id => 12, name => John]`.

# Resource route

This type of routing make easier building RESTful controllers. To made controller RESTful register type of router:

```php
Route::resource('phones');
```

This route create default REST routings:

```php
+-----------+------------------+----------------+--------------------+
| Verb      | Path             | Action         | Used for           |
+-----------+------------------+----------------+--------------------+
| GET       | /phones          | phones#index   | phonesPath()       |
| GET       | /phones/fresh    | phones#name    | freshPhonePath()   |
| POST      | /phones          | phones#create  | phonesPath()       |
| GET       | /phones/:id      | phones#show    | phonePath($id)     |
| GET       | /phones/:id/edit | phones#edit    | editPhonePath($id) |
| PATCH/PUT | /phones/:id      | phones#update  | phonePath($id)     |
| DELETE    | /phones/:id      | phones#destroy | phonePath($id)     |
+-----------+------------------+----------------+--------------------+
```










