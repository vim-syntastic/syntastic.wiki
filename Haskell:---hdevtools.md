# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Anthony Carapetis <anthony.carapetis@gmail.com>

__hdevtools__ is a backend for text editor plugins.
See [the project's page at GitHub][0].

## Note

If you're checking files containing tab characters, then Vim's `tabstop`
must match __hdevtools__'s idea of tabstop, otherwise column numbers
will be shifted.  At the time of this writing, __hdevtools__'s tabstop
is hardcoded to 8, so you should probably add something like this to
your vimrc:
```vim
set tabstop=8
```

[0]: https://github.com/bitc/hdevtools/

