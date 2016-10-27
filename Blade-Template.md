
# Blade Template Documentation

Yeah, I'm sure you've heard about [Laravel Blade Templates](https://laravel.com/docs/5.3/blade). On the surface it's pretty much the same, but it's realized in a much better way and has several useful functionality.

[BladeCompiler](#) is an independent class which you can work with, and has only independent directives, but you can extend it any time.

Available extenders:
* [ViewBladeCompiler](#) - A Blade compiler for a [Viewer](#).

# Table of contents:

Below is a list of supported directives and template formats.

* [Display data](#display-data) - Introduction;
    * [Secured](#secured) - Display data throw `htmlentities` to prevent XSS attacks;
    * [Raw](#raw) - Display raw data;
    * [Comments](#comments) - Writing template comments.
* [Statements](#statements) - Introduction;
    * [If](#if-statement) - If Statement;
    * [Unless](#unless-statement) - Unless Statement;
    * [For](#for-statement) - For statement;
    * [While](#while-statement) - While statement;
    * [Foreach](#foreach-statement) - Foreach statement;
    * [Switch](#switch-statement) - Switch statement;
    * [Verbatim](#verbatim-statement) - Verbatim statement.
* [Directives](#directives) - Introduction;
    * [Stop](#stop) - Stop template execution.
# Statements

## If Statement