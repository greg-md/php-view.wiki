
# View Renderer Loader Documentation

[`\Greg\View\ViewRendererLoader`]() is a special class for [ViewRenderer](#) which will give access only to its public properties and methods.

_Example:_

```php
$viewer = new \Greg\View\Viewer('./views');

$renderer = new \Greg\View\ViewRenderer($viewer, __DIR__ . '/home.php', [
    'author' => 'Greg',
]);

$content = (new ViewRendererLoader($renderer))->_l_o_a_d_();
```

# Methods:

Below is a list of supported methods of the [ViewRendererLoader]():

* [__construct](#__construct) - Constructor of the [ViewRendererLoader]();
* [\_l_o_a_d\_](#_l_o_a_d_) - Load [ViewRenderer](#) and returns its content;

## __construct

This is the constructor of the [ViewRendererLoader]();

```php
__construct(ViewRenderer $renderer);
```

`$renderer` - An instance of [ViewRenderer](#) object;

## \_l_o_a_d\_

Load [ViewRenderer](#) and returns its content.

```php
_l_o_a_d_(): string
```

> **Why it's name is so ugly?**  
> It's simple. To avoid collision and avoid using it as a directive in templates.
