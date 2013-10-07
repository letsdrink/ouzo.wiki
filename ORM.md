# Model definition

This code will map _Category_ class to a _categories_ table with _id_ as a primary key and one column _name_.
```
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
