
# Blade Template Documentation

Yeah, I'm sure you've heard about [Laravel Blade Templates](https://laravel.com/docs/5.3/blade). On the surface it's pretty much the same, but it's realized in a much better way and has several useful functionality.

[BladeCompiler](#) is an independent class which you can work with, and has only independent directives, but you can extend it any time.

Available extenders:
* [ViewBladeCompiler](#) - A Blade compiler for a [Viewer](#).

# Table of contents:

Below is a list of supported directives and template formats.

* **Display data**
    * [Secured](#display-secured-data) - Display data throw `htmlentities` to prevent XSS attacks;
    * [Raw](#display-raw-data) - Display raw data;
    * [Comments](#comments) - Writing template comments.
* **Statements**
    * [If](#if-statement) - If Statement;
    * [Unless](#unless-statement) - Unless Statement;
    * [For](#for-statement) - For statement;
    * [Foreach](#foreach-statement) - Foreach statement;
    * [While](#while-statement) - While statement;
    * [Switch](#switch-statement) - Switch statement;
    * [Verbatim](#verbatim-statement) - Verbatim statement.
* **Directives**
    * [Stop](#stop) - Stop template execution.

## Display secured data

Display data throw `htmlentities` to prevent XSS attacks.

_Example:_

```blade
Hello, {{ $name }}.
```

## Display raw data

Display data as it is.

_Example:_

```blade
Hello, {!! $name !!}.
```

## Comments

Writing template comments.

_Example:_

```blade
{{-- This comment will not be present in the rendered HTML --}}
```

## If Statement

_Example:_

```blade
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

## Unless Statement

_Example:_

```blade
@unless (Auth::check())
    You are not signed in.
@elseunless (Auth::isVerified())
    You should verity your account.
@else
   Hello, {{ Auth::name() }}
@endunless
```

## For Statement

_Example:_

```blade
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor
```

## For Statement

_Example:_

```blade
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor
```