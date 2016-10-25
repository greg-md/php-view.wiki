# Viewer Documentation

[`\Greg\View\Viewer`]() is the main class which initializes a new view manager.

Implements: [`\ArrayAccess`](http://php.net/manual/en/class.arrayaccess.php).

Using traits: [`\Greg\Support\Accessor\ArrayAccessTrait`](#).

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$response = $viewer->render('home', [
    'author' => 'Greg',
]);

$response->send();
```

# Methods:

Below is a list of supported methods of the [Viewer]():

* [__construct](#__construct) - Constructor of the [Viewer]();
* [render](#render) - Render template and returns an [Response](#);
* [renderIfExists](#renderifexists) - Render template if exists and returns an [Response](#);
* [renderContent](#rendercontent) - Render template and return its content;
* [renderContentIfExists](#rendercontentifexists) - Render template if exists and return its content;
* [getCompiledFile](#getcompiledfile) - Get compiled file by template name;
* [assign](#assign) - Assign parameters to all templates;
* [getParams](#getparams) - Get all assigned params;
* [setPaths](#setpaths) - Replace templates directories;
* [addPaths](#addpaths) - Add new templates directories;
* [addPath](#addpath) - Add new template directory;
* [getPaths](#getpaths) - Get templates directories;
* [addExtension](#addextension) - Add new extension;
* [getExtensions](#getextensions) - Get all known extensions;
* [getCompiler](#getcompiler) - Get compiler by extension;
* [getCompilers](#getcompilers) - Get all registered compilers;
* [getCompilersExtensions](#getcompilersextensions) - Get all extensions which has compilers;
* [clearCompiledFiles](#clearcompiledfiles) - Clear all compiled files;
* [directive](#directive) - Register a new directive;
* [hasDirective](#hasdirective) - Check if directive exists;
* [format](#format) - Execute a directive;
* [getRenderer](#getrenderer) - Get [ViewRenderer](#) of the template;
* [getRendererIfExists](#getrendererifexists) - Get [ViewRenderer](#) of the template if exists.

## __construct 

This is the constructor of the Viewer.

```php
__construct(string|array $path, array $params = [])
```

`$path` - Templates directory;  
`$params` - This parameters will be assigned in all templates.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views', [
    'repository' => 'greg-md/php-view',
]);
```

## render

Render template and returns an [Response](#).

```php
render(string $name, array $params = []): \Greg\Support\Http\Response
```

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.

Returns an instance of [`\Greg\Support\Http\Response`](#) object.

_Example:_

```php
$response = $viewer->render('home', [
    'author' => 'Greg',
]);

$response->send();
```

## renderIfExists

Render template if exists and returns an [Response](#). See [`render`](#render) method.

## renderContent

Render template and return its content.

```php
renderContent(string $name, array $params = []): string
```

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.

_Example:_

```php
echo $viewer->renderContent('home', [
    'author' => 'Greg',
]);
```

## renderContentIfExists

Render template if exists and return its content. See [`renderContent`](#rendercontent) method.

## getCompiledFile

Get compiled file by template name.

```php
getCompiledFile(string $name): string
```

`$name` - Template name.

## assign

Assign parameters to all templates.

```php
assign(string|array $key, string $value = null): $this
```

`$key` - Parameter key or an array of parameters;  
`$value` - Parameter value if `$key` is not an array.  

_Example:_

```php
$viewer->assign('author', 'Greg');

$viewer->assign([
    'position' => 'Web Developer',
    'website' => 'http://greg.md/',
]);
```

## getParams

Get all assigned params.

```php
getParams(): array
```

## setPaths

Replace templates directories.

```php
setPaths(array $paths): $this
```

`$paths` - Templates directories.  

_Example:_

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

`$path` - Template directory.  

_Example:_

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

`$extension` - Template extension.  
`$compiler` - Template compiler. Could be an instance of [`\Greg\View\CompilerInterface`](#) or a `callable` function that returns that instance.

_Example:_

```php
$viewer->addExtension('.template');

$viewer->addExtension('.blade.php', function (\Greg\View\Viewer $viewer) {
    return new \Greg\View\ViewBladeCompiler($viewer, './storage');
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

`$extension` - Template extension.

Returns an interface of [`\Greg\View\CompilerInterface`](#).

_Example:_

```php
$compiler = $viewer->getCompiler('.blade.php');

$file = $compiler->getCompiledFile();
```

## getCompilers

Get all registered compilers.

```php
getCompilers(): \Greg\View\CompilerInterface[]
```

Returns an array of [`\Greg\View\CompilerInterface`](#) interfaces.

## getCompilersExtensions

Get all extensions which has compilers.

```php
getCompilersExtensions(): string[]
```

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

`$name` - Directive name;  
`$callable` - Directive executive function.

_Example:_

```php
$viewer->directive('alert', function($message) {
    echo '<script>alert("' . $message . '");</script>';
});
```

## hasDirective

Check if directive exists.

```php
hasDirective($name): boolean
```

## format

Execute a directive.

```php
format(string $name, mixed ...$args): mixed
```

`$name` - Directive name;  
`...$args` - Directive arguments.

_Example:_

```php
$viewer->format('alert', 'I am an alert message!');
```

## getRenderer

Get [ViewRenderer](#) of the template.

```php
getRenderer(string $name, array $params = []): \Greg\View\ViewRenderer
```

`$name` - Template name, relative to registered paths;  
`$params` - Template parameters. Will be available only in this template.

Returns an instance of [`\Greg\View\ViewRenderer`](#) object.

_Example:_

```php
$renderer = $viewer->getRenderer('home', [
    'author' => 'Greg',
]);

echo $renderer->load();
```

## getRendererIfExists

Get [ViewRenderer](#) of the template if exists. See [`getRenderer`](#getrenderer) method.
