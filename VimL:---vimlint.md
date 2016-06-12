# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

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
Please note however that certain error messages can't be turned off this
way.  This is a misfeature of __Vimlint__, rather than a limitation of
syntastic.  You can still ignore these messages using the standard mechanism
of `g:syntastic_vim_vimlint_quiet_messages`:
```vim
let g:syntastic_vim_vimlint_quiet_messages = { 'regex': '\v\[EVL%(105|205)\]' }
```

At the time of this writing the messages that can't be turned off from
`g:syntastic_vimlint_options` are:

* __EVL105__ - global variable defined without `g:`
* __EVL202__ - missing call
* __EVL203__ - parse error in command
* __EVL205__ - missing `scriptencoding`
* __EVL901__ - unknown type
* __EVL902__ - assert error

## Note

__Vimlint__ does __not__ call the `makeprgBuild()` function, and thus ignores
the usual `g:syntastic_vim_vimlint_<option>` variables.

[0]: https://github.com/ynkdir/vim-vimlparser/
[1]: https://github.com/syngan/vim-vimlint/

