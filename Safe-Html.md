The Input class provides the following utilities for outputing safe html.

# stringURLSafe

```php
Input::stringURLSafe($string);
```

Allows outputing a url safe string.

# stringHtmlSafe

```php
Input::stringHtmlSafe($string);
```

Allows outputing a html safe string.

# sprintfHtmlSafe

```php
Input::sprintfHtmlSafe($format, ...$args);
```

PHP builtin `sprintf` but each arg is wrapped in `Input::stringHtmlSafe($string)`.

# printfHtmlSafe

```php
Input::printfHtmlSafe($format, ...$args);
```

PHP builtin `printf` but each arg is wrapped in `Input::stringHtmlSafe($string)`.

# makeAlias

```php
Input::makeAlias($string);
```

Ouputs an alias safe string.