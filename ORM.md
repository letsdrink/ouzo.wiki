# Model definition

```
class Category extends Model
{
    public function __construct($attributes = array())
    {
        parent::__construct(array(
            'attributes' => $attributes,
            'fields' => array('name', 'id_parent')
        ));
    }
}

```





* 'table' - defaults to pluralized class name. E.g. customer_orders for CustomerOrder
* 'primaryKey' - defaults to 'id'
* 'sequence' - defaults to 'table_primaryKey_seq'
* 'hasMany' => array('name' => array('class' => 'Class', 'foreignKey' => 'foreignKey'))
* 'hasOne' => array('name' => array('class' => 'Class', 'foreignKey' => 'foreignKey'))
* 'belongsTo' => array('name' => array('class' => 'Class'))
* 'fields' - mapped column names
* 'attributes' -  array of column => value




## Relations
### Belongs to
### Has one
### Has many

# Working with model objects
## Creating new instances
## Saving and updating
## Validation
## Fetching objects

# Query builder
## Where
## Join
## With
## Count
