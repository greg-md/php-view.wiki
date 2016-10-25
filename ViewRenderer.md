
# ViewRenderer Documentation

[`\Greg\View\ViewRenderer`]() works directly with templates in their loader module.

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
* [render](#render) - Render template with existing parameters;
* [renderIfExists](#renderifexists) - Render template with existing parameters if template exists;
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
* [setParams](#setparams) - Set registered parameters;
* [getParams](#getparams) - Get registered parameters;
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
`$params` - Template parameters.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$renderer = new \Greg\View\ViewRenderer($viewer, __DIR__ . '/home.php', [
    'author' => 'Greg',
]);
```

## render

Render template with existing parameters.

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

Render template with existing parameters if template exists. See [`render`](#render) method.

## partial

Render template.

```php
partial(string $name, array $params = []): string
```

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.

## partialIfExists

Render template if exists. See [`partial`](#partial) method.

## each

Render template for each element in array.

```php
each(string $name, array $values, string $valueKeyName = null, string $emptyName = null, array $params = []): string
```

`$name` - Template name, relative to registered paths;  
`$values` - Values which will be injected in the loop.  
`$emptyName` - Template name to be displayed when $values are empty.  
`$params` - Template parameters. Will be available only in this template.

## eachIfExists

Render template for each element in array if template exists. See [`each`](#each) method.

## extend

Extend template.

```php
extend(string $name): $this
```

`$name` - Template name, relative to registered paths;

## content

Display registered content.

```php
content(): $this
```

## section

Start or register a new section.

```php
section(string $name, string $content = null): $this
```

`$name` - Section name;  
`$content` - Section content.

## parent

Display parent section.

```php
parent(): $this
```

## endSection

Finish and register current section content.

```php
endSection(): $this
```

## show

Finish and display current section content.

```php
show(): $this
```

## displaySection

Display section content.

```php
displaySection(string $name, string $else = null): $this
```

`$name` - Section name;  
`$else` - If the section doesn't exists, you see this content.

## push

Start or add content in a stack.

```php
push(string $name, string $content = null): $this
```

`$name` - Stack name;  
`$content` - Stack content.

## endPush

Finish and add content in a stack.

```php
endPush(): $this
```

## stack

Display stack contents.

```php
stack(string $name, string $else = null): $this
```

`$name` - Stack name;  
`$else` - If the stack doesn't exists, you see this content.

## format

Execute a directive registered in the [Viewer](/greg-md/php-view/wiki/Viewer).

```php
format(string $name, mixed ...$args): mixed
```

`$name` - Directive name;  
`...$args` - Directive arguments.

## setViewer

Set [Viewer](/greg-md/php-view/wiki/Viewer).

```php
setViewer(\Greg\View\Viewer $viewer): $this
```

`$viewer` - [`\Greg\View\Viewer`](/greg-md/php-view/wiki/Viewer).

## getViewer

Get [Viewer](/greg-md/php-view/wiki/Viewer).

```php
getViewer(): \Greg\View\Viewer
```

Returns [`\Greg\View\Viewer`](/greg-md/php-view/wiki/Viewer).

## setParams

Set registered parameters.

```php
setParams(array $params): $this
```

`$params` - Parameters.

## getParams

Get registered parameters.

```php
getParams(): array
```

## setFile

Set registered file.

```php
setFile(string $file): $this
```

`$file` - File full path.

## getFile

Get registered file.

```php
getFile(): string
```

## setExtended

Set extended template.

```php
setExtended(string $name): $this
```

`$name` - Extended template name.

## getExtended

Get extended template.

```php
getExtended(): string
```

## setContent

Set registered content.

```php
setContent(string $content): $this
```

`$content` - Registered content.

## getContent

Get registered content.

```php
getContent(): string
```

## setSections

Set registered sections.

```php
setSections(array $sections): $this
```

`$sections` - Registered sections.

## getSections

Get registered sections.

```php
getSections(): array
```

## hasSection

Check if section exists.

```php
hasSection(string $name): boolean
```

`$name` - Section name.

## setStacks

Set registered stacks.

```php
setStacks(array $stacks): $this
```

`$stacks` - Registered stacks.

## getStacks

Get registered stacks.

```php
getStacks(): array
```

## hasStack

Check if stack exists.

```php
hasStack(string $name): boolean
```

`$name` - Stack name.
