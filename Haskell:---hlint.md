# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Nicolas Wu <nicolas.wu@gmail.com>

__HLint__ is a linter and style checker for Haskell.
See [the project's page][0] for details.

## Note

If you're checking files containing tab characters, Vim's `tabstop`
must match __HLint__'s idea of tabstop, otherwise column numbers will be
shifted.  At the time of this writing __HLint__'s tabstop is hardcoded
to 8, so you should probably add something like this to your vimrc:
```vim
set tabstop=8
```

[0]: http://community.haskell.org/~ndm/hlint/

