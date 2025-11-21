A field can be loaded on its own if you need it outside of the form system.

```php
use HoltBosse\Form\Fields\Input\Input;

$myField = new Input();
$myField->loadFromConfig(
    //config
);
$myField->display();
```