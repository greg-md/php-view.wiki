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
* [extend](#extend) - Extend template;
* [content](#content) - Display registered content;
* [section](#section) - Start or register a new section;
* [parent](#parent) - Display parent section;
* [endSection](#parent) - Finish and register current section content;
* [show](#show) - Finish and display current section content;
* [yieldSection](#yieldsection) - Display section content;
* [push](#push) - Start or add content in a stack;
* [endPush](#endpush) - Finish and add content in a stack;
* [stack](#stack) - Display stack contents;
* [format](#format) - Execute a directive registered in the [Viewer](/greg-md/php-view/wiki/Viewer).
* [load](#load) - Load current template;

Other secundary methods which should be used accurately:

* [getExtended](#getextended) - Get extended template;
* [setContent](#setcontent) - Set content;
* [getContent](#getcontent) - Get content;
* [hasStack](#hasstack) - Check if stack exists;
* [setSections](#setsections) - Replace sections;
* [getSections](#getsections) - Get sections;
* [hasSection](#hassection) - Check if section stacks;
* [setStacks](#setstacks) - Replace stacks;
* [getStacks](#getstacks) - Get stacks;

