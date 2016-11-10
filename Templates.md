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

