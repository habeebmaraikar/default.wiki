## Twig Installation
- https://twig.symfony.com/doc/2.x/intro.html#installation

## How to use Twig as Template Engine
- http://zetcode.com/php/twig/

## Twig Inheritance  `extend` tag
- https://twig.symfony.com/doc/2.x/tags/extends.html
- https://twig.symfony.com/doc/2.x/templates.html

Using these link we can explore a lot about template interitance.

If you want to print a block multiple times we can however use the block as a function:

```
<title>{% block title %}{% endblock %}</title>
<h1>{{ block('title') }}</h1>
```

## `use` tag
- https://twig.symfony.com/doc/2.x/tags/use.html

Template inheritance is one of the most powerful features of Twig but it is limited to single inheritance; a template can only `extend` one other template. This limitation makes template inheritance simple to understand and easy to debug:

Horizontal `use` tag is a way to achieve the same goal as multiple inheritance, but without the associated complexity:

```
{% extends "base.html" %}

{% use "blocks.html" %}

```

## How to compress the source code of twig templates

### Default feature in twig
```
{% spaceless %}
 Your template code with all html css and js 
{% endspaceless %}
```
or 
### Install below plugin  
- https://packagist.org/packages/nochso/html-compress-twig
- To install: `composer require nochso/html-compress-twig`
- To uninstall: `composer remove nochso/html-compress-twig`

```
{% htmlcompress %}
 Your template code with all html css and js 
{% endhtmlcompress %}
```

We can use both also. 

