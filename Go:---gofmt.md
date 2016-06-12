# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Brandon Thomson <bt@brandonthomson.com>

## Note

This syntax checker does not reformat your source code.
Use a `BufWritePre` autocommand towards that end:
```vim
autocmd FileType go autocmd BufWritePre <buffer> Fmt
```

