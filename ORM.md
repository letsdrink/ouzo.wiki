# Model definition

This code will map _Category_ class to a _categories_ table with _id_ as a primary key and one column _name_.
```php
class Category extends Model
{
    public function __construct($attributes = array())
    {
        parent::__construct(array(
            'attributes' => $attributes,
            'fields' => array('name')
        ));
    }
}
```
_Model_ constructor accepts the following parameters:
* **'table'** - defaults to pluralized class name. E.g. customer_orders for `CustomerOrder`
* **'primaryKey'** - defaults to `id`
* **'sequence'** - defaults to `table_primaryKey_seq`
* **'hasMany'** specification of a has-many relation e.g. `array('name' => array('class' => 'Class', 'foreignKey' => 'foreignKey'))`
* **'hasOne'** specification of a has-one relation e.g. `array('name' => array('class' => 'Class', 'foreignKey' => 'foreignKey'))`
* **'belongsTo'** specification of a belongs-to relation e.g. `array('name' => array('class' => 'Class', 'foreignKey' => 'foreignKey'))`
* **'fields'** - mapped column names
* **'attributes'** -  array of `column => value`

Columns specified by **'fields'** parameter will be exposed with magic getter and setter.


# Working with model objects
## Creating new instances

You can create an instance using Model's constructor or `Model::newInstance` method. They both take an array of attributes as an optional parameter.
```php
$user = new User();
$user = new User(array('name' => 'bob'));

$user = User::newInstance(array('name' => 'bob'));
```
Instances created using constructor and `Model::newInstance` method are not inserted into db. Validation is also not performed.

If you want to create, validate and save an instance, you can use `Model::create` method.
```php
$user = User::create(array('name' => 'bob'));
```
If validation fails, ValidationException is thrown.

## Saving and updating

You can save a new instance using `insert` method. It returns the value of the primary key of the newly inserted row.

You can update an existing object using `update` method. 

If you are not sure if an object was already saved you can call `insertOrUpdate` method.

```php
$product = new Product();
$product->name = 'Phone';

$id = $product->insert();

$product->name = 'Super Phone';
$product->update();

$product->name = 'Phone';
$product->insertOrUpdate();
```
## Update of multiple records
You can update specific columns in records matching given criteria.

```php
$affectedRows = User::where(array('name' => 'bob'))->update(array('name' => 'eric'));
```

Issued sql query:
```sql
UPDATE users set name = ? WHERE name = ? Params: ['eric', 'bob']
```
## Validation
You can validate the state of objects with `Model::validate` method.
Just override it in you model and implement all necessary checks.

```php
    public function validate()
    {
        parent::validate();
        $this->validateNotBlank($this->name, 'Name cannot be blank.', 'name');
        $this->validateTrue($this->accepted, 'Accepted should be true');
    }
```
Second parameter specifies the message that will be used in the case of error.
Third parameter specifies the field name so that the corresponding input can be highlighted in the html form.

You can check if a model object is valid by calling `Model::isValid` method.
If validation fails it returns false and sets errors attribute.
You can then see what was wrong calling `getErrors` (for error messages) or `getErrorFields` (for invalid fields).

If your object has relations to other objects and you want to validate them altogether you can call 
`validateAssociated` method passing other objects.

```php
    public function validate()
    {
        parent::validate();
        $this->validateAssociated($this->child);
    }
```

Validation is provided by `Validatable` class. You can easily add validation to other classes by extending `Validatable`. 

## Fetching objects

## Relations

**class** - associated class name.
**foreignKey** - foreign key, 
**referencedColumn** - column referenced by the foreign key. By default it's the primary key of the referenced class.

Note that **foreignKey** and **referencedColumn** mean different things depending on relation type.

### Belongs to
Expresses 1-1 relationship. Use `belongsTo` in a class that contains the foreign key.

### Has one
Expresses 1-1 relationship. Use `hasOne` in a class that contains the key referenced by the foreign key.

### Has many
Expresses One-to-many relationship.


### Inline 

# Query builder
## Where
### Single parameter
Simplest way to filter records is to use where clause on Model class e.g.
```php
User::where(array('login' => 'ouzo'))->fetch();
```
In the above example we are searching for a user, who has login set to ouzo. You can check the log files (or use Stats class in debug mode) to verify that the database query is correct:
```sql
SELECT users.* FROM users WHERE login = ? Params: ["ouzo"]
```
Alternative syntax:
```php
User::where('login = ?', 'ouzo')->fetch();
```
### Multiple parameters
You can specify more than one parameter e.g.
```php
User::where(array('login' => 'ouzo', 'password' => 'abc'))->fetch();
```
Which leads to:
```sql
SELECT users.* FROM users WHERE (login = ? AND password = ?) Params: ["ouzo", "abc"]
```
Alternative syntax:
```php
User::where('login = ? AND password = ?', array('ouzo', 'abc'))->fetch();
```
### Parameters chaining
Where clauses can be chained e.g.
```php
User::where(array('login' => 'ouzo'))
    ->where(array('password' => 'abc'))
    ->fetch();
```
SQL query will be exactly the same as in the previous example.
### Multiple values
If you want to search for any of values equal to given parameter:
```php
User::where(array('login' => array('ouzo', 'admin')))->fetch();
```
It results in:
```sql
SELECT users.* FROM users WHERE login IN (?, ?) Params: ["ouzo", "admin"]
```
It is not possible to use alternative syntax for this type of query.

Please, remember that if you want to retrieve more than one record you need to use fetchAll instead of fetch:
```php
User::where(array('login' => array('ouzo', 'admin')))->fetchAll();
```
### Retrieve all records
All records of given type can be fetched by using empty where clause:
```php
User::where()->fetchAll();
```
Or shortened equivalent:
```php
User:all();
```
## Join
### Relation definition
As a first step relations have to be defined inside a Model class. Let's say there is User, which has one Product. User definition needs `hasOne` relation:
```php
class User extends Model
{
    function __construct($attributes = array())
    {
        parent::__construct(array(
            'attributes' => $attributes,
            'hasOne' => array('product' => array(
                                      'class' => 'Product', 
                                      'foreignKey' => 'user_id')),
            'fields' => array('login', 'password')));
    }
}
```
The relation name is `product`, it uses `Product` class and is mapped by user_id column in the database.
### Single join
Now `join` can be used to retrieve User together with Product:
```php
User::join('product')->fetch();
```
Query:
```sql
SELECT users.*, products.* FROM users LEFT JOIN products ON products.user_id = users.id
```
Product can be referred from User object:
```php
$user = User::join('product')->fetch();
echo $user->product->name;
```

Join can be combined with other parts of query builder (where, limit, offset, order etc.) e.g.
```php
User::join('product')->where(array('products.name' => 'app'))->fetch();
```
Query:
```sql
SELECT users.*, products.* FROM users LEFT JOIN products ON products.user_id = users.id WHERE products.name = ? Params: ["app"]
```
### Multiple joins / join chaining
### Nested joins
### Join with null references
## With
## Count
### Count all records
Counting all records of given type:
```php
User::count()
```
As a result integer with size is returned. Query:
```sql
SELECT count(*) FROM users
```
### Count with where
Count method accepts same arguments as where e.g.
```php
User::count(array('login' => 'ouzo'));
```
Query:
```sql
SELECT count(*) FROM users WHERE login = ? Params: ["ouzo"]
```
## Limit
In order to limit number of records to retrieve use `limit` method with integer argument:
```php
User::where()->limit(10)->fetch();
```
It returns first 10 records:
```sql
SELECT users.* FROM users LIMIT ? Params: [10]
```
## Offset
Usually used with `limit` method, it sets offset (integer) from which records will be retrieved:
```php
User::where()->offset(5)->fetch();
```
 Query:
```sql
SELECT users.* FROM users OFFSET ? Params: [5]
```
Combined with `limit`:
```php
User::where()->limit(10)->offset(5)->fetch();
```
Query:
```sql
SELECT users.* FROM users LIMIT ? OFFSET ? Params: [10, 5]
```
## Order
### Order by one column
To sort the result:
```php
User::where()->order('login')->fetch();
```
Query:
```sql
SELECT users.* FROM users ORDER BY login
```
### Order by multiple columns
If array is given as an argument the method sorts by multiple columns:
```php
User::where()->order(array('login', 'id'))->fetch();
```
Query:
```sql
SELECT users.* FROM users ORDER BY login, id
```
### Sort direction
Ascending or descending:
```php
User::where()->order(array('login asc', 'id desc'))->fetch();
```
Query:
```sql
SELECT users.* FROM users ORDER BY login asc, id desc
```


       