# ViewRenderer Documentation

[`\Greg\View\ViewRenderer`]() works directly with templates, via `$this` property.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$renderer = new \Greg\View\ViewRenderer($viewer, __DIR__ . '/home.php', [
    'author' => 'Greg',
]);

$renderer->section('header', 'I am a header!');

$renderer->setContent('I am a content!');

$content = (new ViewRendererLoader($renderer))->_l_o_a_d_();
```

# Methods:

Below is a list of supported methods of the [ViewRenderer]():

* [__construct](#__construct) - Constructor of the [ViewRenderer]();
* [render](#render) - Render template with existing params;
* [renderIfExists](#renderifexists) - Render template with existing params if template exists;
* [partial](#partial) - Render template;
* [partialIfExists](#partialifexists) - Render template if exists;
* [each](#each) - Render template for each element in array;
* [eachIfExists](#eachifexists) - Render template for each element in array if template exists;
* [extend](#extend) - Extend template;
* [content](#content) - Display registered content;
* [section](#section) - Start or register a new section;
* [parent](#parent) - Display parent section;
* [endSection](#parent) - Finish and register current section content;
* [show](#show) - Finish and display current section content;
* [displaySection](#displaysection) - Display section content;
* [push](#push) - Start or add content in a stack;
* [endPush](#endpush) - Finish and add content in a stack;
* [stack](#stack) - Display stack contents;
* [format](#format) - Execute a directive registered in the [Viewer](/greg-md/php-view/wiki/Viewer);
* [setViewer](#setciewer) - Set [Viewer](/greg-md/php-view/wiki/Viewer);
* [getViewer](#getviewer) - Get [Viewer](/greg-md/php-view/wiki/Viewer);
* [setParams](#setparams) - Set registered params;
* [getParams](#getparams) - Get registered params;
* [setFile](#setfile) - Set registered file;
* [getFile](#getfile) - Get registered file;
* [setExtended](#setextended) - Set extended template;
* [getExtended](#getextended) - Get extended template;
* [setContent](#setcontent) - Set registered content;
* [getContent](#getcontent) - Get registered content;
* [setSections](#setsections) - Set registered sections;
* [getSections](#getsections) - Get registered sections;
* [hasSection](#hassection) - Check if section exists;
* [setStacks](#setstacks) - Set registered stacks;
* [getStacks](#getstacks) - Get registered stacks;
* [hasStack](#hasstack) - Check if stack exists.

## __construct 

This is the constructor of the [ViewRenderer]();

```php
__construct(Viewer $viewer, string $file, array $params = [])
```

`$viewer` - [Viewer](/greg-md/php-view/wiki/Viewer);  
`$file` - Template file;  
`$params` - Template params.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$renderer = new \Greg\View\ViewRenderer($viewer, __DIR__ . '/home.php', [
    'author' => 'Greg',
]);
```

## render

Render template with existing params.

```php
render(string $name, array $params = []): string
```

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.

_Example:_

```php
echo $renderer->render('header', [
    'title' => 'I am a header!',
]);
```

## renderIfExists

Render template with existing params if template exists. See [`render`](#render) method.

## partial

Render template.

```php
partial(string $name, array $params = []): string
```

## partialIfExists

Render template if exists. See [`partial`](#partial) method.

```php

```

## each

Render template for each element in array.

```php

```

## eachIfExists

Render template for each element in array if template exists.

```php

```

## extend

Extend template.

```php

```

## content

Display registered content.

```php

```

## section

Start or register a new section.

```php

```

## parent

Display parent section.

```php

```

## endSection

Finish and register current section content.

```php

```

## show

Finish and display current section content.

```php

```

## displaySection

Display section content.

```php

```

## push

Start or add content in a stack.

```php

```

## endPush

Finish and add content in a stack.

```php

```

## stack

Display stack contents.

```php

```

## format

Execute a directive registered in the [Viewer](/greg-md/php-view/wiki/Viewer).

```php

```

## setViewer

Set [Viewer](/greg-md/php-view/wiki/Viewer).

```php

```

## getViewer

Get [Viewer](/greg-md/php-view/wiki/Viewer).

```php

```

## setParams

Set registered params.

```php

```

## getParams

Get registered params.

```php

```

## setFile

Set registered file.

```php

```

## getFile

Get registered file.

```php

```

## setExtended

Set extended template.

```php

```

## getExtended

Get extended template.

```php

```

## setContent

Set registered content.

```php

```

## getContent

Get registered content.

```php

```

## setSections

Set registered sections.

```php

```

## getSections

Get registered sections.

```php

```

## hasSection

Check if section exists.

```php

```

## setStacks

Set registered stacks.

```php

```

## getStacks

Get registered stacks.

```php

```

## hasStack

Check if stack exists.

```php

```
