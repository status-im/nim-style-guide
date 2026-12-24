## Comments `[formatting.comments]`

Use simple single-line comments:

```nim
# This is a good comment.

## This is a good documentation comment.
## To span multiple lines, simply add more line comments.
```

Prefer comments that take the whole line to comments at the end of a line:

```nim
# This is a better way to leave a comment...
var x: int # ...that this one.
```

Do not use multiline or legacy `discard` comments:

```nim
#[
This is a bad comment.
]#

##[ This is a bad comment
as well.
]##

discard """ This is an ancient
Nim 0.13.0 style comment.
"""
```

### Practical notes

* When edited, single line comments produce smaller and cleaner diffs.
* Single-line comments are easier to work with for tools like Lint.
* Comments that take the whole line are easier to spot and preserve location when the related code is changed unlike the comments at the end of lines.
