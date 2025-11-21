A sample Form flow in php is provided with submit and validation

```php
use HoltBosse\Form\Form;

$myForm = new Form("/path/to/form/form.json");

if($myForm->isSubmitted()) {
    $myForm->setFromSubmit();

    if($myForm->validate()) {
        //success, go to new page, show message, etc
    } else {
        //show user error
    }
} else {
    $myForm->display();
}
```