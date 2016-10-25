# Viewer Documentation

[`\Greg\View\Viewer`]() is the main class which initializes a new view manager.

Implements [`\ArrayAccess`](http://php.net/manual/en/class.arrayaccess.php).

Using traits [`\Greg\Support\Accessor\ArrayAccessTrait`](#).

**Example:**

```php
$viewer = new \Greg\View\Viewer('./views');

$response = $viewer->render('home', [
    'author' => 'Greg',
]);

$response->send();
```

# Methods:

Below is a list of supported methods of the Viewer:

* [__construct](#__construct) - Constructor of the Viewer.
* [render](#render) - Render a template by name.
* [renderIfExists](#renderifexists) - Render a template by name if template exists.
* [getRenderer](#getrenderer) - Get an instance of `\Greg\View\ViewRenderer` by template name.
* [getRendererIfExists](#getrendererifexists) - Get an instance of `\Greg\View\ViewRenderer` by template name if template exists.
* [assign](#assign) - Assign parameters to all templates.
* [setPaths](#setpaths) - Replace templates directories.
* [addPaths](#addpaths) - Add new templates directories.
* [addPath](#addpath) - Add new template directory.
* [getPaths](#getpaths) - Get templates directories.
* [addExtension](#addextension) - Add new extension.
* [getExtensions](#getextensions) - Get all known extensions.
* [getCompiler](#getcompiler) - Get compiler by extension.
* [getCompilers](#getcompilers) - Get all registered compilers.
* [getCompilersExtensions](#getcompilersextensions) - Get all extensions which has compilers.
* [getFile](#getfile) - Get file path by template name.
* [clearCompiledFiles](#clearcompiledfiles) - Clear all compiled files.
* [directive](#directive) - Register a new directive.
* [format](#format) - Execute a directive.

## __construct 

This is the constructor of the Viewer.

```php
__construct(string|array $path, array $params = [])
```

**Arguments:**

`$path` - Templates directory;  
`$params` - This parameters will be assigned in all templates.

## render

Render a template by name.

```php
render(string $name, array $params = [], boolean $returnAsString = false): \Greg\Support\Http\Response|string
```

**Arguments:**

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.  
`$returnAsString` - If `true`, returned content will be a string, otherwise will return an instance of `\Greg\Support\Http\Response` object.

**Example:**

```php
$response = $viewer->render('home', [
    'author' => 'Greg',
]);

$response->send();
```

## renderIfExists

Render a template by name if template exists. See [`render`](#render) method.

## getRenderer

Get an instance of `\Greg\View\ViewRenderer` by template name.

```php
getRenderer(string $name, array $params = []): \Greg\View\ViewRenderer
```

**Arguments:**

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.

**Return:** An instance of `\Greg\View\ViewRenderer`.

**Example:**

```php
$renderer = $viewer->getRenderer('home', [
    'author' => 'Greg',
]);

echo $renderer->load();
```

## getRendererIfExists

Get an instance of `\Greg\View\ViewRenderer` by template name if template exists. See [`getRenderer`](#getrenderer) method.

## assign

Assign parameters to all templates.

```php
assign(string|array $key, string $value = null): $this
```

**Arguments:**

`$key` - Parameter key or an array of parameters;  
`$value` - Parameter value if `$key` is not an array.  

**Example:**

```php
$viewer->assign('author', 'Greg');

$viewer->assign([
    'position' => 'Web Developer',
    'website' => 'http://greg.md/',
]);
```

## setPaths

Replace templates directories.

```php
setPaths(array $paths): $this
```

**Arguments:**

`$paths` - Templates directories.  

**Example:**

```php
$viewer->setPaths([
    './views',
]);
```

## addPaths

Add new templates directories. See [`setPaths`](#setpaths) method.

```php
addPaths(array $paths): $this
```

## addPath

Add new template directory.

```php
addPath(string $path): $this
```

**Arguments:**

`$path` - Template directory.  

**Example:**

```php
$viewer->addPath('./views');
```

## getPaths

Get templates directories.

```php
getPaths(): array
```

## addExtension

Add new extension.

```php
addExtension(string $extension, \Greg\View\CompilerInterface|callable $compiler = null): $this
```

**Arguments:**

`$extension` - Template extension.  
`$compiler` - Template compiler. Could be an instance of `\Greg\View\CompilerInterface` or a callable function that returns that instance.

**Example:**

```php
$viewer->addExtension('.template');

$viewer->addExtension('.blade.php', function (Viewer $viewer) {
    return new ViewBladeCompiler($viewer, './storage');
});
```

## getExtensions

Get all known extensions.

```php
getExtensions(): string[]
```

## getCompiler

Get compiler by extension.

```php
getCompiler(string $extension): \Greg\View\CompilerInterface
```

**Arguments:**

`$extension` - Template extension.

**Example:**

```php
$compiler = $viewer->getCompiler('.blade.php');

$file = $compiler->getCompiledFile();
```

## getCompilers

Get all registered compilers.

```php
getCompilers(): \Greg\View\CompilerInterface[]
```

## getCompilersExtensions

Get all extensions which has compilers.

```php
getCompilersExtensions(): string[]
```

## getFile

Get file path by template name.

```php
getFile(string $name): string
```

**Arguments:**

`$name` - Template name.

## clearCompiledFiles

Clear all compiled files.

```php
clearCompiledFiles(): $this
```

## directive

Register a new directive.

```php
directive(string $name, callable $callable): $this
```

**Arguments:**

`$name` - Directive name;  
`$callable` - Directive executive function.

**Example:**

```php
$viewer->directive('alert', function($message) {
    echo '<script>alert("' . $message . '");</script>';
});
```

## format

Execute a directive.

```php
format(string $name, mixed ...$args): mixed
```

**Arguments:**

`$name` - Directive name;  
`...$args` - Directive arguments.

**Example:**

```php
$viewer->format('alert', 'I am an alert message!');
```