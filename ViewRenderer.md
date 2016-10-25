# ViewRenderer Documentation

[`\Greg\View\ViewRenderer`]() works directly with templates.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$renderer = new \Greg\View\ViewRenderer($viewer, __DIR__ . '/home.php', [
    'author' => 'Greg',
]);

$renderer->section('header', 'I am a header!');

echo $renderer->render('home');
```

# Methods:

Below is a list of supported methods of the [ViewRenderer]():

* [__construct](#__construct) - Constructor of the [ViewRenderer]();
* [render](#render) - Render template with existent params;
* [renderIfExists](#renderifexists) - Render template if exists, with existent params;
* [partial](#partial) - Render template;
* [partialIfExists](#partialifexists) - Render template if exists;
* [each](#each) - Render template for each element in array;
* [eachIfExists](#eachifexists) - Render template if exists, for each element in array;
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
* [format](#format) - Execute a directive registered in the [Viewer](/greg-md/php-view/wiki/Viewer);

Other secundary methods which should be used accurately:

* [getExtended](#getextended) - Get extended template;
* [setContent](#setcontent) - Set content;
* [getContent](#getcontent) - Get content;
* [hasStack](#hasstack) - Check if stack exists;
* [setSections](#setsections) - Replace sections;
* [getSections](#getsections) - Get sections;
* [hasSection](#hassection) - Check if section stacks;
* [setStacks](#setstacks) - Replace stacks;
* [getStacks](#getstacks) - Get stacks.

