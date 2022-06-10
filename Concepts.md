# Concepts

To better understand how fzshell works it is beneficial to define some terms first.

### line buffer

The line you can see on the screen that contains a cursor. The same line is also kept in memory and can be manipulated.

### left buffer (lbuffer)

The part of a line buffer that is strictly to the left of a cursor. It is the only part changed by fzshell.
What is under and to the right of the cursor is untouched.

### completion source

A command and mapping and filtering functions that return a list of items to use as completions.

### finder

A window used to search through entries. Right now fzshell uses modified [go-fuzzyfinder](https://github.com/ktr0731/go-fuzzyfinder).

### Go template

A string evaluated by a template engine. Can contain template expression that start with `{{` and end with `}}`. Expressions are evaluated and replaced with the results of those evaluations in order to receive a text.

### Go template expression

Parts of a template that designated by double curly brackets `{{`. They can contain functions, variables and other subexpressions like assignments, iteration and chaining.

