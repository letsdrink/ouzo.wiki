Model template generator is console tool for creating Model classes. Generator read information about database table and transform it into Ouzo Model class.

### Basic example
Change current path to project directory (e.g. myproject):

`cd myproject`

Generate Model class body for table **users** containing three columns: _id_, _login_, _password_:

`php shell.php \\ModelTemplateGenerator -t=users`

Should output model User:
~~~~
<?php
namespace Model;

use Ouzo\Model;

/**
 * @property string login
 * @property string password
*/

class User extends Model
{
    private $_fields = array('login', 'password');

    public function __construct($attributes = array())
    {
        parent::__construct(array(
            'table' => 'users',
            'primaryKey' => 'id',
            'attributes' => $attributes,
            'fields' => $this->_fields));
    }
}
~~~~
As you see _id_ is table primary key.

You could save automatically generated class to file by specifying `-f=/path/to/file.php` option.

### Model Template Generator options

`php shell.php \\ModelTemplateGenerator OPTIONS`

OPTIONS are:

* `-t=table_name` _[required]_ - table name for Model that you want generate
* `-c=ClassName` _[optional]_ - specify this option to override Model class name
* `-f=/path/to/file.php` _[optional]_ - specify file to save generated class. If file already exist will not be overwritten.
* `-p=prefix` _[optional]_ _[default: **t** ]_ - table prefix. Prefix is omitted in class name. E.g. for **t_users** table will be generated Model **User**. 

If no option specified application will print help message

