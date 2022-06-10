


# Keybindings

By default you need to press `Ctrl-n` to run fzshell. However, you can change it
with the environment variable `$FZSHELL_BIND_KEY`.
Take into account that `bash` and `zsh` have different syntax for keybinding.

### bash

Default value for keybinding is `\C-n`. To set binding to `Ctrl-x` for example,
you need run this command somewhere in your `.bashrc`:

```bash
export FZSHELL_BIND_KEY="\C-b"
``` 

### zsh

Default value for keybinding is `^n`. To set binding to `Ctrl-x` for example,
you need run this command somewhere in your `.bashrc`:

```bash
export FZSHELL_BIND_KEY="^x"
``` 

# fzshell.yaml

The root of configuration file can contain only one element:

- `completions`

## completions
 
`completions` is a list of completion definition objects.

```yaml
completions:
  - pattern: 'cat (\w+\.json) \| jq (\..*)'
    cmd: 'jq $2 $1 | jq keys | jq  ". []"'
    map: '{{ ternary (printf ".%s" .item) (printf "[%s]" .item) (hasPrefix "\"" .item) }}'
    preview: '{{ shell "jq " ._2 .item " " ._1 }}'

  - pattern: "jq '?(\\.[^']*)'? (\\w+.json)"
    replacement: jq '{{ .item }}' {{ ._2 }}
    cmd: 'jq $1 $2 | jq keys | jq  ". []"'
    map: '{{ ._1 }}{{ printf "[%s]" .item }}'
    preview: >
      {{ shell "jq '" .item "' " ._2 }}

  - pattern: "docker rm"
    cmd: "docker ps -a --format '{{.Names}}\t{{.ID}}\t{{.Image}}\t{{.Status}}'"
    map: ' {{ .item | split "\t" | mapGet "_0" }}'
```

### pattern

`pattern` field MUST be defined for a definition to be valid. It contains a string value
that is used as a golang regular expression to match against line buffer. It can contain
subexpressions (`(foo)`) and named subexpressions (`(?P<foo>bar)`). Text matched by those
expressions can be referenced by chosen names (`foo`) in the case of named subexpressions or 
 indices preceded by an underscore (`_1`). 

### cmd

`cmd` field MAY be defined in a definition. It is the shell expression that will evaluated to 
generate completions. If `cmd` is not defined, the line buffer 
