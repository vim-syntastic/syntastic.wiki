# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Kamil Kisiel <kamil@kamilkisiel.net>

This syntax checker does not reformat your source code.
Use a `BufWritePre` autocommand towards that end:
```vim
autocmd FileType go autocmd BufWritePre <buffer> Fmt
```

## Checker options

<dl>
<dt>g:syntastic_go_go_build_args (string; default: '-buildmode=archive')</dt>
<dd>arguments passed to <code>go build</code></dd>
<dt>g:syntastic_go_go_test_args (string; default: '-buildmode=archive')</dt>
<dd>arguments passed to <code>go test</code>.</dd>
</dl>

