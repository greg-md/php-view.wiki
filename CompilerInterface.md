
# Compiler Interface Documentation

[`\Greg\View\CompilerInterface`]() is an interface of a compiler.

_Example:_

```php
class FooCompiler implements \Greg\View\CompilerInterface
{
    public function getCompiledFile($file)
    {
        // @todo return compiled file.
    }

    public function removeCompiledFiles()
    {
        // @todo remove all compiled files from compilation path.
    }
}
```

# Methods:

Below is a list of required methods of the [CompilerInterface]():

* [getCompiledFile](#getcompiledfile) - Get compiled file;
* [removeCompiledFiles](#removecompiledfiles) - Remove all compiled files from compilation path.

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
