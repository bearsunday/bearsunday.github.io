---
layout: docs-en
title: HTML (Qiq)
category: Manual
permalink: /manuals/1.0/en/html-qiq.html
---

# HTML (Qiq)

## Setup

Install `bear/qiq-module` in composer to get HTML view in Qiq.

```bash
composer require bear/qiq-module
```

Next, Provide a directory to store templates and helpers.

```
cd /path/to/project
cp -r vendor/bear/qiq-module/var/qiq var
```

Provide the `html` context file `src/Module/HtmlModule.php` and install `QiqModule`.

```php?start_inline
namespace MyVendor\MyPackage\Module;

use BEAR\Package\AbstractAppModule;
use BEAR\QiqModule\QiqModule;


class HtmlModule extends AbstractAppModule
{
    protected function configure()
    {
        $this->install(new QiqModule($this->appMeta->appDir . '/var/qiq/template'));
    }
}```

## Change context

Change the context of `bin/page.php` to enable `html`.

```bash
$context = 'cli-html-app';
```

## Template 

Prepare the template for the Index resource in `var/qiq/template/Page/Index.php`.

```
{% raw %}<h1>{{h $greeting }}</h1>{% endraw %}
```

Each value of the ResourceObject's `$body` is assigned to the template as a variable named by its key.

```bash
php bin/page.php get /
200 OK
content-type: text/html; charset=utf-8

<h1>Hello BEAR.Sunday</h1>
```

### Links {#links}

A link declared with `#[Link]` is available in the template as `$_link` (BEAR.QiqModule 2.2+). Its `href` and `title` are the strings HAL `_links` carries.

```php?start_inline
#[Link(rel: 'next', href: '/articles{?page}', title: 'Next')]
public function onGet(int $page = 1): static
{
    $this->body['page'] = $page + 1;

    return $this;
}
```

```
{% raw %}<a href="{{h $_link['next']['href'] }}">{{h $_link['next']['title'] }}</a>{% endraw %}
```

See [URI Template](uri_template.html) for the notation.

Reading a rel that is not declared throws `LinkException`.

## Custom helper

[Custom Helpers](https://qiqphp-ja.github.io/1.x/helpers/custom.html#1-8-4) will be created in the `Qiq\Helper\` namespace. Example: `Qiq\Helper\Foo`.

Specify the `Qiq\Helper` in the `autoload` of composer.json (e.g: [composer.json](https://github.com/bearsunday/BEAR.QiqModule/blob/1.x/demo/composer.json#L26)) and run `composr dump-autoload` to enable to autoload the custom helper class. Custom helpers placed in the specified directory will be made available.


## ProdModule

Install a module in ProdModule to render the error page as HTML in production and to compile the templates at build time.

```php
class ProdModule extends AbstractModule
{
    protected function configure()
    {
        $this->install(new QiqErrorModule);
        $this->install(new QiqProdModule);
    }
}
```

The [compile](production.html#compile-steps) writes the templates into `var/build/{context}/qiq`, and production serves them from there, read-only. Booting before compiling stops with `TemplateNotCompiledException`.

The previous form, `new QiqProdModule($cachePath)`, keeps working and compiles at serve time into the path — deprecated.

The argument-less form requires BEAR.QiqModule 2.1+ and BEAR.Package 1.24+.

