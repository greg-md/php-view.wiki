
# View Blade Compiler Documentation

[`\Greg\View\ViewBladeCompiler`]() is an template compiler of the [Viewer](#).

Extends: [`\Greg\View\BladeCompiler`](#).

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$compiler = new \Greg\View\ViewBladeCompiler($viewer, './storage');

include $compiler->getCompiledFile(__DIR__ . '/home.blade.php');
```

# Methods:

Below is a list of supported methods of the [ViewBladeCompiler]():

It includes all methods from [BladeCompiler](#).

* [__construct](#__construct) - Constructor of the [ViewBladeCompiler]();
* [directive](#directive) - Register a new Viewer directive.

## __construct 

This is the constructor of the [ViewBladeCompiler]();

```php
__construct(\Greg\View\Viewer $viewer, string $compilationPath)
```

`$viewer` - An instance of [Viewer](#);
`$compilationPath` - Compiled files path;

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$compiler = new \Greg\View\ViewBladeCompiler($viewer, './storage');
```

## directive

Register a new Viewer directive.

```php
directive(string $name, callable $callable): $this
```

`$name` - Directive name;  
`$callable` - Directive executive function.

_Example:_

```php
$compiler->directive('alert', function($message) {
    return '<script>alert("' . addslashes($message) . '")</script>';
});
```
