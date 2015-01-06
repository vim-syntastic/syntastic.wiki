Maintainer:  LCD 47 <lcd047@gmail.com>

__Vimlint__ is a lint checker for VimL written in pure VimL, based on
Yukihiro Nakadaira's [vimlparser][0].  See [the project's page][1] for
details.

To install it, you have to install both [vimlint][1] and
[vimlparser][0].

## Options:

The errors reported by the checkercan be enabled or disabled by setting
the variable `g:syntastic_vimlint_options` to a dictionary of error
codes and level values, with the same syntax as `g:vimlint#config`.  For
example, to disable reports about usused arguments:
```vim
let g:syntastic_vimlint_options = { 'EVL103': 1 }
```
See `:help g:vimlint#config` and `:help vimlint-errorcode` for more
details.

## Note:

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_vim_vimlint_<option>` variables.

[0]: https://github.com/ynkdir/vim-vimlparser/
[1]: https://github.com/syngan/vim-vimlint/
