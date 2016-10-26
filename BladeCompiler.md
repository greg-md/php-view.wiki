
# Blade Compiler Documentation

[`\Greg\View\BaldeCompiler`]() is an independent template compiler.

Implements: [`\Greg\View\CompilerInterface`](#).

_Example:_

```php
$compiler = new \Greg\View\BladeCompiler('./storage');

include $compiler->getCompiledFile(__DIR__ . '/home.blade.php');
```

# Methods:

Below is a list of supported methods of the [BaldeCompiler]():

* [__construct](#__construct) - Constructor of the [BaldeCompiler]();
* [getCompiledFile](#getcompiledfile) - Get compiled file;
* [removeCompiledFiles](#removecompiledfiles) - Remove all compiled files from compilation path;
* [setCompilationPath](#setcompilationpath) - Set compilation path;
* [getCompilationPath](#getcompilationpath) - Get compilation path;
* [addDirective](#adddirective) - Add template directive;
* [addEmptyDirective](#addemptydirective) - Add empty template directive;
* [addOptionalDirective](#addoptionaldirective) - Add template directive with optional parameters.

## __construct 

This is the constructor of the [BaldeCompiler]();

```php
__construct(string $compilationPath)
```

`$compilationPath` - Compiled files path;

_Example:_

```php
$compiler = new \Greg\View\BaldeCompiler('./storage');
```

## getCompiledFile

Get compiled file.

```php
getCompiledFile(string $file): string
```

`$file` - Template file;

## removeCompiledFiles

Remove all compiled files from compilation path.

```php
removeCompiledFiles(): $this
```

## setCompilationPath

Set compilation path.

```php
setCompilationPath(string $path): $this
```

`$path` - Compilation path;

## getCompilationPath

Get compilation path.

```php
getCompilationPath(): string
```

## addDirective

Add template directive.

```php
addDirective(string $name, callable $compiler)
```

`$name` - Directive name;  
`$compiler` - Directive callable compiler.

## addEmptyDirective

Add empty template directive. See [`addDirective`](#adddirective) method.

## addOptionalDirective

Add template directive with optional parameters. See [`addDirective`](#adddirective) method.
