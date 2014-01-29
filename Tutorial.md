# Creating the application
We’re going to create a new Ouzo app called myproject.

We will start with the default skeleton.

`composer.phar create-project letsdrink/ouzo-app:dev-master myproject`

This will create an Ouzo application called myproject in a directory called myproject.

Now we have to update the configuration in `myproject/config/prod/ConfigPanel.php`

We need to configure the application path:
`$config['global']['prefix_system'] = '/myproject';`

and db connection:

```php
$config['db']['dbname'] = 'app';
$config['db']['user'] = 'user';
$config['db']['pass'] = 'passwd';
$config['db']['driver'] = 'pgsql';
$config['db']['host'] = '127.0.0.1';
$config['db']['port'] = '5432';
```

Make sure that the db exists. If you use postgres, you can type these commands in the terminal:
`createdb -e -O user app`

Next, we have to prepare the db schema:
`./db.sh db:migrate`

This will run the default migration and create default tables.

//TODO apache config

At this point, you can open [http://localhost/myproject](http://localhost/myproject) in your browser.
You can click around and test sample user management.


## Skeleton app explained

Let's walk through the code and see how it works.

File myproject/config/routes.php contains configuration of routing.
You can run `php shell.php \\Routes` to see all routs exposed by your app.

`Route::get('/', 'users#index');` instructs ouzo that requests to '/' are handled by method **index** in **UsersController**.
```
class UsersController extends Controller
{
    public function init()
    {
        $this->layout->setLayout('sample_layout');
    }

    public function index()
    {
        $this->view->users = User::all();
        $this->view->render();
    }
...
```
Function **init** sets layout used by this controller. The default layout adds "Ouzo Framework!" banner and includes bootstrap files.


In the **index** function, we fetch and assign all users to the **users** view variable. 
You can access this variable in a view as a field ($this->users).

In the next line we render a view. By default view name is derived from controller and method names. In this case it will be `Users/index` which means file `view/Users/index.phtml` will be used.
You can render other views by passing a parameter to the render method.

Let's see our model.
```
class User extends Model
{
    function __construct($attributes = array())
    {
        parent::__construct(array(
            'attributes' => $attributes,
            'fields' => array('login', 'password')));
    }

    public function validate()
    {
        parent::validate();
        $this->validateNotBlank($this->login, 'Login cannot be blank');
    }

}
```
User class is mapped to the **users** table, primary key defaults to **id** and sequence to **users_id_seq**.
Parameters **fields** defines columns that will be exposed as model attributes.
You pass additional options to override the default mapping.
```php
        parent::__construct(array(
            'table' => 'other_name'
            'primaryKey' => 'other_id',
            'sequence' => 'other_sequence'
            'attributes' => $attributes,
            'fields' => array('login', 'password')));
```


TODO: formHelper