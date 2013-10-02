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
Function **init** sets layout used