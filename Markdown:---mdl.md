# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Charles Beynon <etothepiipower@gmail.com>

__Markdown lint tool__ is a style checker for Markdown files.
See [the project's page at GitHub][0] for details.

## Installation

To install __Markdown lint__, run:
```sh
gem install mdl
```

## Note

You can also use the __Node.js__-based [markdownlint-cli][1] as
a checker instead of __mdl__.  To do that, you have to point
`g:syntastic_markdown_mdl_exec` to `markdownlint`, and set
`g:syntastic_markdown_mdl_args` to an empty string (or to a set of
valid __markdownlint-cli__ options):

```vim
let g:syntastic_markdown_mdl_exec = 'markdownlint'
let g:syntastic_markdown_mdl_args = ''
```

[0]: https://github.com/mivok/markdownlint
[1]: https://github.com/igorshubovych/markdownlint-cli

