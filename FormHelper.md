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
linkTo("Name", "url", array('class' => 'btn')) // => <a href="url" class="btn">Name</a>
```