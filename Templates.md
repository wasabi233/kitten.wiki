# Intro to Templates -- Jinja<br>
open by google cloud engine
```C
~/udacity$ dev_appserver.py app
```
A template library is a library to build complicated html library-- Jinja2
(build into Google cloud
[Jinja2 website](http://jinja.pocoo.org)

## Variable substitution 
```html
{{ variable }}
```
Just like print

## Statement Syntax<br>
```html
{% statement %}
output
{% endstatement %}
```
e.g.
```html
{% if name == "wasabi" %}
Hello, wasabi.
{% else %}
Who are u?
{% endif %}
```

## For Loop Syntax
```html
{% for statement %}
{% endfor %}
```

## Escaping Templates
- Filter `|esacpe`
```html
{% for item in items %}
    <li>{{ item |escape}}</li>
{% endfor %}
```
- autoesacpe set to True
```html
jinja_env = jinja2.Environment(loader = jinja2.FileSystemLoader(template_dir),
                                autoescape = True)
```
> Always automatically escape variables when possible<br>
> Minimize code in templates<br>
> Minimize html in code<br>

## Template Inheritance
title(same)<br>
code<br>
footer(same)<br>

In `base.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>My templates</title>
</head>
<body style="margin: 0">
    <h1 style="background-color: #ddd; color: #888; margin: 0; height: 50px">WASABI TEMPLATES!</h1>
    {% block content %}<!-- content is the name of block -->
    {% endblock %}
</body>
</html>
```
and in other html, add content after the extends block:
```html
{% extends "base.html" %}
```
## Conclusion
- separate different type of code
- make more readable code
- make more secure website
- html can be easier to modify 