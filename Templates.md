# Intro to Templates -- Jinja
A template library is a library to build complicated html library-- Jinja2
(build into Google cloud
jinja.pocoo.org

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
> Always automatically escape variables when possible
> Minimize code in templates
> Minimize html in code

