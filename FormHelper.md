## escapeText
Convert special characters to HTML entities

**Parameters:** `$text`

## escapeNewLine
Changes new lines to &lt;br&gt; and converts special characters to HTML entities.

**Parameters:** `$text`

## linkTo
Creates a link tag.

**Parameters:** `$name`, `$href`, `$attributes = array()`

**Example:**
```php
linkTo("Name", "url", array('class' => 'btn')) //=> <a href="url" class="btn">Name</a>
```

## labelTag
Creates a label tag.

**Parameters:** `$name`, `$content`, `$attributes = array()`

**Example:**
```php
labelTag("name", "A Label", array('class' => 'pretty')) //=> <label for="name" class="pretty">A Label</label>
```

## hiddenTag
Creates a hidden input tag.

**Parameters:** `$name`, `$value`, `$attributes = array()`

**Example:**
```php
hiddenTag("name", "value", array('id' => 'my-id')) //=> <input type="hidden" name="name" value="value" id="my-id"/>
```
