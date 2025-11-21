Once [installed](https://github.com/holtbosse/form/wiki/Install) you can proceed to set up the library in your project

## Registering Fields

It is recommended that you do the following steps your applications index.php file or somewhere else close to the start of your programs flow

```php
Form::registerField($fieldName, $formFieldClass);
```

* `$fieldName`: this is a string for field type that you want to reference the field by in your json/php
* `$formFieldClass` classname thats loadable from anywhere (for example: `"HoltBosse\\Form\\Fields\\Input\\Input"`)

## Aliasing Fields

Say that you have an old field name that you want to rename, this allows you to add an alias to the new name so that you dont have to update all your existing json/php

```php
Form::registerFieldAlias($oldName, $newName);
```

* `$oldName`: the name of the field before it was changed
* `$newName`: the name of new field

## Next Steps

Now that you have seen how to register fields, lets put it together to show our first field: https://github.com/holtbosse/form/wiki/First-Field-Demo