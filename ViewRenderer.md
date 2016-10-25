# ViewRenderer Documentation

[`\Greg\View\ViewRenderer`]() works directly with templates.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$renderer = new \Greg\View\ViewRenderer($viewer, __DIR__ . '/home.php', [
    'author' => 'Greg',
]);

echo $renderer->load();
```

# Methods:

Below is a list of supported methods of the [ViewRenderer]():

* [__construct](#__construct) - Constructor of the [ViewRenderer]();
* [render](#render) - Render template with existent params and returns its content;
* [renderIfExists](#renderifexists) - Render template with existent params if exists and returns its content;
* [partial](#partial) - Render template with new params and returns its content;
* [partialIfExists](#partialifexists) - Render template with new params if exists and returns its content;
* [each](#each) - Render template for each element in the array and returns joined contents;
* [eachIfExists](#eachifexists) - Render template for each element in the array if exists and returns joined contents;
