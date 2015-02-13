Maintainer:  LCD 47 <lcd047@gmail.com>

__Vimlint__ is a lint checker for VimL written in pure VimL, based on Yukihiro
Nakadaira's [vimlparser][0].  See [the project's page][1] for details.

To install it you have to install both [vimlint][1] and [vimlparser][0].

## Checker Options

The errors reported by __Vimlint__ are configurable by setting the variable
`g:syntastic_vimlint_options` to a dictionary of error codes and level
values, with the same syntax as __Vimlint__'s `g:vimlint#config`.  See
`:help g:vimlint#config` and `:help vimlint-errorcode` for more details.

For example, to ignore unused argument warnings:
```vim
let g:syntastic_vimlint_options = { 'EVL103': 1 }
```

## Note

__Vimlint__ does __not__ call the `makeprgBuild()` function, and thus ignores
the usual `g:syntastic_vim_vimlint_<option>` variables.

[0]: https://github.com/ynkdir/vim-vimlparser/
[1]: https://github.com/syngan/vim-vimlint/
