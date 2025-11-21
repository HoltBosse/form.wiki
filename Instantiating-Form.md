# Form

## Json

A form can be loaded as a path to a json file.

```php
use HoltBosse\Form\Form;

$myForm = new Form('/path/to/form/form.json');
```

## Object

A form can be loaded as an object, this is useful if you want to define a form in code or modify the properties before loading it into the form object.

```php
use HoltBosse\Form\Form;

$myFormObject = json_decode(file_get_contents('/path/to/form/form.json'));
$myForm = new Form($myFormObject);
```