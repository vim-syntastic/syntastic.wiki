# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Anthony Carapetis <anthony.carapetis@gmail.com>

__ghc-mod__ is a backend command to enrich Haskell programming on
editors including Emacs, Vim, and Sublime.  See [the project's page][0]
for more information.

## Notes

__ghc-mod__ versions 5.4.0 and later are no longer supported.  Please consider
using [ghcmod-vim][2] instead of syntastic for working with these versions.

If you work with `.hsc` files you might want to use [this wrapper][1] for
__ghc-mod__.  Just install it in your $PATH and point syntastic to it:
```vim
let g:syntastic_haskell_ghc_mod_exec = 'ghc-mod.sh'
```

[0]: http://www.mew.org/~kazu/proj/ghc-mod/en/
[1]: https://gist.github.com/lcd047/7796203
[2]: https://github.com/eagletmt/ghcmod-vim

