The form class implements `JsonSerializable` so a form object can be json encoded as simply as:

```php
json_encode($myForm);
```

The `deserializeJson` method is provided for decoding a json string into the form class.