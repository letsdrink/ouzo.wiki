```php
<?php $form = formFor($this->user); ?>
        <?php echo $form->start($this->url, $this->method, array('class' => 'form-horizontal')); ?>

        <?php echo $form->label('login', array('class' => 'control-label col-lg-2')); ?>
        <?php echo $form->checkboxField("name",  array('class' => 'my-class')); ?>
        <?php echo $form->hiddenField("name", array('id' => 'my-id')) ; ?>
        <?php echo $form->textField('login') ?>
        <?php echo $form->textArea("name") ; ?>
        <?php echo $form->passwordField("password") ; ?>
        <?php echo $form->selectField('person', array('bob' => 'Bob', 'fred' => 'Fred'), array('class' => "my-select"), 'select person'); ?>
<?php echo $form->end(); ?>
```



## label
Creates a label tag.

**Parameters:** `$field`, `$options = array()`

**Example:**
```php
$form->label("name", array('class' => 'pretty')) 
//=> <label for="name" class="pretty">A Label</label>
// assuming that there's a translation for modelName.name e.g. user.name => A Label
```

## hiddenField
Creates a hidden input tag.

**Parameters:** `$field`, `$options = array()`

**Example:**
```php
$form->hiddenField("name", array('id' => 'my-id'))
//=> <input type="hidden" id="my-id" name="user[name]" value="">
```

## textField
Creates a text input tag.

**Parameters:** `$name`, `$value`, `$attributes = array()`

**Example:**
```php
$form->textField('login')
//=> <input type="text" id="user_login" name="user[login]" value="thulium">
```

## textArea
Creates a textarea tag.

**Parameters:** `$field`, `$options = array()`

**Example:**
```php
$form->textArea("name")
//=> <textarea id="user_name" name="user[name]"></textarea>
```

## checkboxField
Creates a checkbox input tag.

**Parameters:** `$field`, `$options = array()`

**Example:**
```php
$form->checkboxField("cool",  array('class' => 'my-class'))
//=>
//<input type="checkbox" value="1" id="user_cool" name="user[cool]" class="my-class">
//<input name="user[cool]" type="hidden" value="0">

```

## selectField
Creates a select tag.

**Parameters:** `$field`, `$items = array()`, `$options = array()`, `$promptOption = null`

**Example:**
```php
$form->selectField('person', array('bob' => 'Bob', 'fred' => 'Fred'), array('class' => "my-select"), 'select person')
//=>
//<select id="user_person" name="user[person]" class="my-select">
//  <option value="" selected="">select person</option>
//  <option value="bob">Bob</option><option value="fred">Fred</option>
//</select>
```

## passwordField
Creates a password input tag.

**Parameters:** `$field`, `$options = array()`

**Example:**
```php
$form->passwordField("name",  array('class' => 'my-class')) 
//=>
//<input type="password" id="user_password" name="user[password]" value="value">

```