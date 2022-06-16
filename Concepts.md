# Concepts

To better understand how fzshell works it is beneficial to define some terms first.

### line buffer

The line you can see on the screen that contains a cursor. The same line is also kept in memory and can be manipulated.

### finder

A window used to search through entries. Right now fzshell uses modified [fzf](https://github.com/mnowotnik/fzf).

### Go template

A string evaluated by a template engine. Can contain template expression that start with `{{` and end with `}}`. Expressions are evaluated and replaced with the results of those evaluations in order to receive a text.

### Go template expression

Parts of a template that designated by double curly brackets `{{`. They can contain functions, variables and other subexpressions like assignments, iteration and chaining.

