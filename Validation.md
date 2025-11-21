Server Side validation is handled by [respect/validation](https://github.com/Respect/Validation) for which the docs can be found at: https://respect-validation.readthedocs.io/en/2.4/.

## Form Fields Validation

> [!CAUTION]
> Previously this used to be string names, and is depreciated and should be replaced.

### JSON

The filter property should be set to an object of string keys an array values. The keys should be respect/validation rules and the array params to be passed in as arguements if needed (use a blank array as default).

An example:
```json
"filter":{
    "StringVal": [],
    "Length": [0, 255]
}
```
This example checks that the field is set to a string and length is between 0 and 255.

See https://github.com/holtbosse/form/wiki/Input-Validation for more details on how this json object rule is parsed to a validator instance.

Please Refer to respect/validation [docs](https://respect-validation.readthedocs.io/en/2.4/) for more details.

### PHP

if using php, the filter property can be set to a validation instance, for example always valid:

```php
v::alwaysValid()
```

Please Refer to respect/validation [docs](https://respect-validation.readthedocs.io/en/2.4/) for more details.